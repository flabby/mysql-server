# Page Version Unavailable Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a foreground InnoDB readpage failure path for storage page-version-unavailable errors that returns retryable MySQL error 1205 instead of crashing mysqld.

**Architecture:** Introduce a dedicated `dberr_t`, keep old buffer pool APIs intact, and add opt-in error-aware read/fetch paths for foreground row search. The first vertical slice uses DBUG injection to prove that `buf_read_page_low()` cleans failed `bpage` state, the fetch layer propagates `DB_PAGE_VERSION_UNAVAILABLE`, and the handler maps it to `HA_ERR_LOCK_WAIT_TIMEOUT`.

**Tech Stack:** MySQL 8.0 C++ InnoDB code, DBUG fault injection, MTR tests in `mysql-test/suite/innodb`.

---

## File Map

- `storage/innobase/include/db0err.h`: define `DB_PAGE_VERSION_UNAVAILABLE`.
- `storage/innobase/handler/ha_innodb.cc`: map the new error to `HA_ERR_LOCK_WAIT_TIMEOUT`.
- `storage/innobase/include/buf0rea.h`: declare an error-aware foreground page read helper.
- `storage/innobase/buf/buf0rea.cc`: clean up failed `bpage` state, add bounded short retry wrapper, keep `buf_read_page()` compatibility.
- `storage/innobase/include/buf0buf.h`: declare an opt-in `buf_page_get_gen_with_error()` wrapper.
- `storage/innobase/buf/buf0buf.cc`: add error propagation state to `Buf_fetch`, stop fatal corruption retry for the new error, and implement the error-aware wrapper.
- `storage/innobase/fil/fil0fil.cc`: add DBUG-only injection for foreground sync reads.
- `storage/innobase/row/row0sel.cc`: migrate the ordinary row-search page fetch calls that can safely return `dberr_t`.
- `mysql-test/suite/innodb/t/page_version_unavailable.test`: MTR coverage for retryable failure and cleanup.
- `mysql-test/suite/innodb/r/page_version_unavailable.result`: expected MTR output.

---

### Task 1: Add the Internal Error and SQL Mapping

**Files:**
- Modify: `storage/innobase/include/db0err.h`
- Modify: `storage/innobase/handler/ha_innodb.cc`

- [ ] **Step 1: Add the new InnoDB error code**

In `storage/innobase/include/db0err.h`, add the new value after `DB_IO_PARTIAL_FAILED`:

```cpp
  /** Storage cannot serve the requested page version. */
  DB_PAGE_VERSION_UNAVAILABLE,
```

The surrounding block should become:

```cpp
  /** Partial IO request failed */
  DB_IO_PARTIAL_FAILED,
  /** Storage cannot serve the requested page version. */
  DB_PAGE_VERSION_UNAVAILABLE,
  /** Transaction was forced to rollback by a higher priority transaction */
  DB_FORCED_ABORT,
```

- [ ] **Step 2: Map the new error to 1205**

In `storage/innobase/handler/ha_innodb.cc`, inside `convert_error_code_to_mysql()`, add this case immediately before `case DB_LOCK_WAIT_TIMEOUT:`:

```cpp
    case DB_PAGE_VERSION_UNAVAILABLE:
      return (HA_ERR_LOCK_WAIT_TIMEOUT);
```

The surrounding block should become:

```cpp
    case DB_PAGE_VERSION_UNAVAILABLE:
      return (HA_ERR_LOCK_WAIT_TIMEOUT);

    case DB_LOCK_WAIT_TIMEOUT:
      /* Starting from 5.0.13, we let MySQL just roll back the
      latest SQL statement in a lock wait timeout. Previously, we
      rolled back the whole transaction. */
```

Do not call `thd_mark_transaction_to_rollback()` in the new case. This condition should behave like a retryable statement error, not a deadlock.

- [ ] **Step 3: Verify the code compiles through preprocessing**

Run:

```bash
git diff --check
```

Expected: no output and exit status 0.

- [ ] **Step 4: Commit**

```bash
git add storage/innobase/include/db0err.h storage/innobase/handler/ha_innodb.cc
git commit -m "innodb: add page version unavailable error"
```

---

### Task 2: Add DBUG Injection for Foreground Sync Reads

**Files:**
- Modify: `storage/innobase/fil/fil0fil.cc`

- [ ] **Step 1: Add a fail-once counter**

Near the top of `storage/innobase/fil/fil0fil.cc`, after the existing file-scope includes and before `Fil_shard::do_io()`, add a debug-only counter:

```cpp
#ifdef UNIV_DEBUG
static std::atomic<uint32_t> innodb_page_version_unavailable_once{0};
#endif /* UNIV_DEBUG */
```

If `std::atomic` is not already available in this translation unit through existing includes, add:

```cpp
#include <atomic>
```

- [ ] **Step 2: Add the injection in `Fil_shard::do_io()`**

In `Fil_shard::do_io()`, after `auto aio_mode = get_AIO_mode(req_type, sync);` and inside the `if (req_type.is_read())` branch, add:

```cpp
#ifdef UNIV_DEBUG
    DBUG_EXECUTE_IF("innodb_page_version_unavailable_once",
                    innodb_page_version_unavailable_once.store(
                        1, std::memory_order_relaxed););

    DBUG_EXECUTE_IF("innodb_page_version_unavailable_always", {
      if (sync) {
        return DB_PAGE_VERSION_UNAVAILABLE;
      }
    });

    if (sync &&
        innodb_page_version_unavailable_once.exchange(
            0, std::memory_order_relaxed) > 0) {
      return DB_PAGE_VERSION_UNAVAILABLE;
    }
#endif /* UNIV_DEBUG */
```

This intentionally applies only to synchronous reads. Do not inject into asynchronous read-ahead in the first version.

- [ ] **Step 3: Verify formatting and scope**

Run:

```bash
git diff --check
```

Expected: no whitespace errors.

- [ ] **Step 4: Commit**

```bash
git add storage/innobase/fil/fil0fil.cc
git commit -m "test: inject page version unavailable reads"
```

---

### Task 3: Make Foreground `buf_read_page_low()` Clean Up the New Error

**Files:**
- Modify: `storage/innobase/include/buf0rea.h`
- Modify: `storage/innobase/buf/buf0rea.cc`

- [ ] **Step 1: Declare an error-aware foreground read helper**

In `storage/innobase/include/buf0rea.h`, after `buf_read_page()` declaration, add:

```cpp
/** High-level foreground page read with explicit error propagation.
@param[in]      page_id         page id
@param[in]      page_size       page size
@return DB_SUCCESS if the page has been read, otherwise the read error */
dberr_t buf_read_page_with_error(const page_id_t &page_id,
                                 const page_size_t &page_size);
```

- [ ] **Step 2: Clean up `DB_PAGE_VERSION_UNAVAILABLE` in `buf_read_page_low()`**

In `storage/innobase/buf/buf0rea.cc`, replace the current error branch:

```cpp
  if (*err != DB_SUCCESS) {
    if (IORequest::ignore_missing(type) || *err == DB_TABLESPACE_DELETED) {
      buf_read_page_handle_error(bpage);
      return (0);
    }

    ut_error;
  }
```

with:

```cpp
  if (*err != DB_SUCCESS) {
    if (IORequest::ignore_missing(type) || *err == DB_TABLESPACE_DELETED ||
        *err == DB_PAGE_VERSION_UNAVAILABLE) {
      buf_read_page_handle_error(bpage);
      return (0);
    }

    ut_error;
  }
```

This is the critical crash-prevention change. The failed page descriptor must be removed before any caller retries or returns an error.

- [ ] **Step 3: Implement `buf_read_page_with_error()`**

In `storage/innobase/buf/buf0rea.cc`, replace the existing `buf_read_page()` body with an error-aware helper plus compatibility wrapper:

```cpp
dberr_t buf_read_page_with_error(const page_id_t &page_id,
                                 const page_size_t &page_size) {
  dberr_t err;

  const ulint count = buf_read_page_low(&err, true, 0, BUF_READ_ANY_PAGE,
                                        page_id, page_size, false);

  srv_stats.buf_pool_reads.add(count);

  if (err == DB_TABLESPACE_DELETED) {
    ib::error(ER_IB_MSG_141) << "trying to read page " << page_id
                             << " in nonexisting or being-dropped tablespace";
  }

  /* Increment number of I/O operations used for LRU policy. */
  buf_LRU_stat_inc_io();

  if (count > 0) {
    return DB_SUCCESS;
  }

  return err == DB_SUCCESS ? DB_ERROR : err;
}

bool buf_read_page(const page_id_t &page_id, const page_size_t &page_size) {
  return buf_read_page_with_error(page_id, page_size) == DB_SUCCESS;
}
```

Do not add retry in this task. This task proves cleanup and error propagation first.

- [ ] **Step 4: Verify formatting**

Run:

```bash
git diff --check
```

Expected: no output.

- [ ] **Step 5: Commit**

```bash
git add storage/innobase/include/buf0rea.h storage/innobase/buf/buf0rea.cc
git commit -m "innodb: clean up unavailable page reads"
```

---

### Task 4: Propagate the New Error Through Buffer Fetch

**Files:**
- Modify: `storage/innobase/include/buf0buf.h`
- Modify: `storage/innobase/buf/buf0buf.cc`

- [ ] **Step 1: Add an error-aware public wrapper declaration**

In `storage/innobase/include/buf0buf.h`, after `buf_page_get_gen()` declaration, add:

```cpp
/** Error-aware variant of buf_page_get_gen().
Returns nullptr and stores an error in err when the page could not be fetched.
Only opt-in foreground paths should use this variant. */
buf_block_t *buf_page_get_gen_with_error(const page_id_t &page_id,
                                         const page_size_t &page_size,
                                         ulint rw_latch, buf_block_t *guess,
                                         Page_fetch mode,
                                         ut::Location location, mtr_t *mtr,
                                         dberr_t *err,
                                         bool dirty_with_no_latch = false);
```

- [ ] **Step 2: Add error state to `Buf_fetch`**

In `storage/innobase/buf/buf0buf.cc`, add a member to `Buf_fetch<T>`:

```cpp
  /** Last page fetch error for error-aware callers. */
  dberr_t m_err{DB_SUCCESS};
```

Place it after `size_t m_retries{};`.

- [ ] **Step 3: Change `Buf_fetch::read_page()` to return `dberr_t`**

Change the declaration:

```cpp
  /** Initiate a read request from persistent store. */
  void read_page();
```

to:

```cpp
  /** Initiate a read request from persistent store. */
  dberr_t read_page();
```

Then replace the function body with:

```cpp
template <typename T>
dberr_t Buf_fetch<T>::read_page() {
  const dberr_t err = buf_read_page_with_error(m_page_id, m_page_size);

  if (err == DB_SUCCESS) {
    /* Avoid doing read-ahead for parallel scans (well, at least currently this
    flag is used only during the parallel scans). This would cause unnecessary
    IO when the process is already being parallelized on higher level of
    abstraction. */
    if (m_mode != Page_fetch::SCAN) {
      buf_read_ahead_random(m_page_id, m_page_size, ibuf_inside(m_mtr));
    }
    m_retries = 0;
    return DB_SUCCESS;
  }

  if (err == DB_PAGE_VERSION_UNAVAILABLE) {
    m_err = err;
    return err;
  }

  if (m_retries < BUF_PAGE_READ_MAX_RETRIES) {
    ++m_retries;

    DBUG_EXECUTE_IF("innodb_page_corruption_retries",
                    m_retries = BUF_PAGE_READ_MAX_RETRIES;);
    return DB_FAIL;
  }

  ib::fatal(UT_LOCATION_HERE, ER_IB_MSG_74)
      << "Unable to read page " << m_page_id << " into the buffer pool after "
      << BUF_PAGE_READ_MAX_RETRIES
      << " attempts. The most probable cause of this error may"
         " be that the table has been corrupted. Or, the table was"
         " compressed with with an algorithm that is not supported by "
         "this"
         " instance. If it is not a decompress failure, you can try to "
         "fix"
         " this problem by using innodb_force_recovery. Please "
         "see " REFMAN " for more details. Aborting...";

#if defined UNIV_DEBUG || defined UNIV_BUF_DEBUG
  ut_ad(fsp_skip_sanity_check(m_page_id.space()) || ++buf_dbg_counter % 5771 ||
        buf_validate());
#endif /* UNIV_DEBUG || UNIV_BUF_DEBUG */

  return DB_ERROR;
}
```

- [ ] **Step 4: Stop `get()` loops on propagated error**

In both `Buf_fetch_normal::get()` and `Buf_fetch_other::get()`, replace:

```cpp
    /* Page not in buf_pool: needs to be read from file */
    read_page();
```

with:

```cpp
    /* Page not in buf_pool: needs to be read from file */
    const dberr_t err = read_page();
    if (err == DB_FAIL) {
      continue;
    }
    if (err != DB_SUCCESS) {
      return err;
    }
```

Do this in both fetch implementations.

- [ ] **Step 5: Add an internal `buf_page_get_gen_impl()`**

Refactor `buf_page_get_gen()` into an implementation helper:

```cpp
static buf_block_t *buf_page_get_gen_impl(const page_id_t &page_id,
                                          const page_size_t &page_size,
                                          ulint rw_latch,
                                          buf_block_t *guess,
                                          Page_fetch mode,
                                          ut::Location location, mtr_t *mtr,
                                          dberr_t *err,
                                          bool dirty_with_no_latch) {
  if (err != nullptr) {
    *err = DB_SUCCESS;
  }

  /* Move the current buf_page_get_gen() body here. */
}
```

Inside the outer fetch loop, after calling `fetch.single_page()`, add:

```cpp
  if (block == nullptr && err != nullptr && fetch.m_err != DB_SUCCESS) {
    *err = fetch.m_err;
    return nullptr;
  }
```

Keep existing callers unchanged by rewriting `buf_page_get_gen()` as:

```cpp
buf_block_t *buf_page_get_gen(const page_id_t &page_id,
                              const page_size_t &page_size, ulint rw_latch,
                              buf_block_t *guess, Page_fetch mode,
                              ut::Location location, mtr_t *mtr,
                              bool dirty_with_no_latch) {
  return buf_page_get_gen_impl(page_id, page_size, rw_latch, guess, mode,
                               location, mtr, nullptr,
                               dirty_with_no_latch);
}
```

Add the new wrapper:

```cpp
buf_block_t *buf_page_get_gen_with_error(const page_id_t &page_id,
                                         const page_size_t &page_size,
                                         ulint rw_latch, buf_block_t *guess,
                                         Page_fetch mode,
                                         ut::Location location, mtr_t *mtr,
                                         dberr_t *err,
                                         bool dirty_with_no_latch) {
  ut_a(err != nullptr);
  return buf_page_get_gen_impl(page_id, page_size, rw_latch, guess, mode,
                               location, mtr, err,
                               dirty_with_no_latch);
}
```

- [ ] **Step 6: Verify no old caller is forced to handle the new error**

Run:

```bash
rg -n "buf_page_get_gen_with_error|buf_page_get_gen\\(" storage/innobase/row/row0sel.cc storage/innobase/buf/buf0buf.cc storage/innobase/include/buf0buf.h
```

Expected: `buf_page_get_gen_with_error` appears only in the declaration and implementation until Task 5.

- [ ] **Step 7: Commit**

```bash
git add storage/innobase/include/buf0buf.h storage/innobase/buf/buf0buf.cc
git commit -m "innodb: propagate unavailable page fetch errors"
```

---

### Task 5: Add Short Foreground Retry Budget

**Files:**
- Modify: `storage/innobase/buf/buf0rea.cc`

- [ ] **Step 1: Add retry constants**

Near `BUF_READ_AHEAD_PEND_LIMIT`, add:

```cpp
static constexpr std::chrono::milliseconds
    BUF_PAGE_VERSION_UNAVAILABLE_RETRY_BUDGET{300};
static constexpr std::array<std::chrono::milliseconds, 4>
    BUF_PAGE_VERSION_UNAVAILABLE_RETRY_DELAYS{
        std::chrono::milliseconds{10}, std::chrono::milliseconds{20},
        std::chrono::milliseconds{50}, std::chrono::milliseconds{100}};
```

If needed, add includes:

```cpp
#include <array>
#include <chrono>
#include <thread>
```

- [ ] **Step 2: Add a retry helper**

Above `buf_read_page_with_error()`, add:

```cpp
static std::chrono::milliseconds buf_page_version_unavailable_delay(
    size_t attempt, std::chrono::milliseconds remaining) {
  std::chrono::milliseconds delay{
      BUF_PAGE_VERSION_UNAVAILABLE_RETRY_DELAYS.back()};

  if (attempt < BUF_PAGE_VERSION_UNAVAILABLE_RETRY_DELAYS.size()) {
    delay = BUF_PAGE_VERSION_UNAVAILABLE_RETRY_DELAYS[attempt];
  }

  if (delay > remaining) {
    delay = remaining;
  }

  return delay;
}
```

This first implementation uses deterministic delays. Add randomized jitter only after the deterministic MTR is stable, because MTR result files should not depend on timing randomness.

- [ ] **Step 3: Wrap `buf_read_page_with_error()` in bounded retry**

Replace the direct single-read implementation from Task 3 with:

```cpp
dberr_t buf_read_page_with_error(const page_id_t &page_id,
                                 const page_size_t &page_size) {
  const auto start = std::chrono::steady_clock::now();
  size_t attempt = 0;

  for (;;) {
    dberr_t err;

    const ulint count = buf_read_page_low(&err, true, 0, BUF_READ_ANY_PAGE,
                                          page_id, page_size, false);

    srv_stats.buf_pool_reads.add(count);

    if (err == DB_TABLESPACE_DELETED) {
      ib::error(ER_IB_MSG_141) << "trying to read page " << page_id
                               << " in nonexisting or being-dropped tablespace";
    }

    /* Increment number of I/O operations used for LRU policy. */
    buf_LRU_stat_inc_io();

    if (count > 0) {
      return DB_SUCCESS;
    }

    if (err != DB_PAGE_VERSION_UNAVAILABLE) {
      return err == DB_SUCCESS ? DB_ERROR : err;
    }

    const auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
        std::chrono::steady_clock::now() - start);

    if (elapsed >= BUF_PAGE_VERSION_UNAVAILABLE_RETRY_BUDGET) {
      return err;
    }

    const auto remaining = BUF_PAGE_VERSION_UNAVAILABLE_RETRY_BUDGET - elapsed;
    const auto delay = buf_page_version_unavailable_delay(attempt, remaining);

    if (delay.count() <= 0) {
      return err;
    }

    ++attempt;
    std::this_thread::sleep_for(delay);
  }
}
```

Do not sleep inside `buf_read_page_low()`. That function must finish cleanup before this wrapper sleeps.

- [ ] **Step 4: Verify the retry helper is foreground-only**

Run:

```bash
rg -n "buf_read_page_with_error|BUF_PAGE_VERSION_UNAVAILABLE_RETRY" storage/innobase
```

Expected: only `buf0rea.cc`, `buf0rea.h`, and `buf0buf.cc` use the foreground retry helper.

- [ ] **Step 5: Commit**

```bash
git add storage/innobase/buf/buf0rea.cc
git commit -m "innodb: retry unavailable foreground page reads briefly"
```

---

### Task 6: Migrate the Ordinary Row Search Fetches

**Files:**
- Modify: `storage/innobase/row/row0sel.cc`

- [ ] **Step 1: Migrate the cursor restore page fetch**

At the `buf_page_get_gen()` call around `row0sel.cc:1025`, change the call to `buf_page_get_gen_with_error()` and handle the error:

```cpp
        dberr_t page_err = DB_SUCCESS;
        cur_block = buf_page_get_gen_with_error(
            page_id_t(space_id, page_no), page_size, RW_S_LATCH, nullptr,
            Page_fetch::NORMAL, UT_LOCATION_HERE, mtr, &page_err);

        if (cur_block == nullptr && page_err == DB_PAGE_VERSION_UNAVAILABLE) {
          return page_err;
        }
```

If the surrounding function currently cannot return `dberr_t`, do not force this migration in that location. Leave the old call there and migrate only the main `row_search_mvcc()` path in the next step.

- [ ] **Step 2: Migrate the main `row_search_mvcc()` page fetch**

At the `buf_page_get_gen()` call around `row0sel.cc:3204`, replace:

```cpp
      buf_block_t *block = buf_page_get_gen(
          page_id, page_size, RW_S_LATCH, nullptr, Page_fetch::SCAN,
          UT_LOCATION_HERE, &mtr);
```

with:

```cpp
      dberr_t page_err = DB_SUCCESS;
      buf_block_t *block = buf_page_get_gen_with_error(
          page_id, page_size, RW_S_LATCH, nullptr, Page_fetch::SCAN,
          UT_LOCATION_HERE, &mtr, &page_err);

      if (block == nullptr && page_err == DB_PAGE_VERSION_UNAVAILABLE) {
        mtr_commit(&mtr);
        return page_err;
      }
```

Adjust latch mode and fetch mode to match the exact existing call. Preserve all existing arguments except the added `&page_err`.

- [ ] **Step 3: Preserve existing EOF/not-found behavior**

After migration, inspect every new `block == nullptr` branch. The only new branch should be:

```cpp
if (block == nullptr && page_err == DB_PAGE_VERSION_UNAVAILABLE) {
  mtr_commit(&mtr);
  return page_err;
}
```

Do not convert `DB_PAGE_VERSION_UNAVAILABLE` to `DB_END_OF_INDEX`, `DB_RECORD_NOT_FOUND`, or `DB_CORRUPTION`.

- [ ] **Step 4: Verify call sites**

Run:

```bash
rg -n "DB_PAGE_VERSION_UNAVAILABLE|buf_page_get_gen_with_error" storage/innobase/row/row0sel.cc
```

Expected: migrated row-search call sites explicitly check `DB_PAGE_VERSION_UNAVAILABLE`.

- [ ] **Step 5: Commit**

```bash
git add storage/innobase/row/row0sel.cc
git commit -m "innodb: return unavailable page errors from row search"
```

---

### Task 7: Add Observability

**Files:**
- Modify: `storage/innobase/include/srv0mon.h`
- Modify: `storage/innobase/srv/srv0mon.cc`
- Modify: `storage/innobase/buf/buf0rea.cc`

- [ ] **Step 1: Add monitor counter IDs**

In `storage/innobase/include/srv0mon.h`, inside the "Buffer Page I/O specific counters" enum block, add the new counters after `MONITOR_MODULE_BUF_PAGE`:

```cpp
  MONITOR_PAGE_VERSION_UNAVAILABLE,
  MONITOR_PAGE_VERSION_UNAVAILABLE_RETRIES,
```

The block should start like this:

```cpp
  /* Buffer Page I/O specific counters. */
  MONITOR_MODULE_BUF_PAGE,
  MONITOR_PAGE_VERSION_UNAVAILABLE,
  MONITOR_PAGE_VERSION_UNAVAILABLE_RETRIES,
  MONITOR_INDEX_LEAF_PAGE_READ,
```

- [ ] **Step 2: Add monitor counter metadata**

In `storage/innobase/srv/srv0mon.cc`, after the `"module_buffer_page"` entry and before `MONITOR_INDEX_LEAF_PAGE_READ`, add:

```cpp
    {"page_version_unavailable", "buffer_page_io",
     "Storage page version unavailable read failures", MONITOR_NONE,
     MONITOR_DEFAULT_START, MONITOR_PAGE_VERSION_UNAVAILABLE},

    {"page_version_unavailable_retries", "buffer_page_io",
     "Storage page version unavailable read retries", MONITOR_NONE,
     MONITOR_DEFAULT_START, MONITOR_PAGE_VERSION_UNAVAILABLE_RETRIES},
```

- [ ] **Step 3: Increment counters in the retry wrapper**

In `storage/innobase/buf/buf0rea.cc`, include monitor definitions if they are not already included:

```cpp
#include "srv0mon.h"
```

Inside `buf_read_page_with_error()`, when `err == DB_PAGE_VERSION_UNAVAILABLE`, increment the failure counter before retry budget checks:

```cpp
    MONITOR_ATOMIC_INC(MONITOR_PAGE_VERSION_UNAVAILABLE);
```

Immediately before `std::this_thread::sleep_for(delay);`, increment the retry counter:

```cpp
    MONITOR_ATOMIC_INC(MONITOR_PAGE_VERSION_UNAVAILABLE_RETRIES);
```

- [ ] **Step 4: Add rate-limited final-failure warning**

In `storage/innobase/buf/buf0rea.cc`, add this file-scope debug-friendly limiter near the retry constants:

```cpp
static std::atomic<std::chrono::steady_clock::rep>
    buf_page_version_unavailable_last_log{0};
```

If needed, add:

```cpp
#include <atomic>
```

Add this helper above `buf_read_page_with_error()`:

```cpp
static void buf_page_version_unavailable_log_final(
    const page_id_t &page_id, std::chrono::milliseconds waited) {
  const auto now = std::chrono::steady_clock::now().time_since_epoch().count();
  auto expected =
      buf_page_version_unavailable_last_log.load(std::memory_order_relaxed);
  const auto min_interval =
      std::chrono::duration_cast<std::chrono::steady_clock::duration>(
          std::chrono::seconds{10})
          .count();

  if (now - expected < min_interval) {
    return;
  }

  if (!buf_page_version_unavailable_last_log.compare_exchange_strong(
          expected, now, std::memory_order_relaxed)) {
    return;
  }

  ib::warn() << "Storage cannot serve requested page version for page "
             << page_id << " after waiting " << waited.count()
             << " ms; returning retryable SQL error";
}
```

Call it immediately before returning final `DB_PAGE_VERSION_UNAVAILABLE` when the retry budget is exhausted:

```cpp
      buf_page_version_unavailable_log_final(page_id, elapsed);
      return err;
```

- [ ] **Step 5: Verify counter definitions**

Run:

```bash
rg -n "PAGE_VERSION_UNAVAILABLE|page_version_unavailable" storage/innobase/include/srv0mon.h storage/innobase/srv/srv0mon.cc storage/innobase/buf/buf0rea.cc
```

Expected: enum IDs, metadata rows, counter increments, and final warning helper all appear.

- [ ] **Step 6: Commit**

```bash
git add storage/innobase/include/srv0mon.h storage/innobase/srv/srv0mon.cc storage/innobase/buf/buf0rea.cc
git commit -m "innodb: observe unavailable page version reads"
```

---

### Task 8: Add MTR Coverage

**Files:**
- Create: `mysql-test/suite/innodb/t/page_version_unavailable.test`
- Create: `mysql-test/suite/innodb/r/page_version_unavailable.result`

- [ ] **Step 1: Write the MTR test**

Create `mysql-test/suite/innodb/t/page_version_unavailable.test`:

```sql
--source include/have_debug.inc
--source include/have_innodb.inc

CREATE TABLE t_page_version_unavailable (
  id INT PRIMARY KEY,
  c INT NOT NULL,
  pad CHAR(100) NOT NULL DEFAULT ''
) ENGINE=InnoDB;

INSERT INTO t_page_version_unavailable VALUES
  (1, 10, REPEAT('a', 100)),
  (2, 20, REPEAT('b', 100));

SELECT * FROM t_page_version_unavailable WHERE id = 1;

SET SESSION debug = '+d,innodb_page_version_unavailable_always';
--error ER_LOCK_WAIT_TIMEOUT
SELECT * FROM t_page_version_unavailable WHERE id = 1;
SET SESSION debug = '-d,innodb_page_version_unavailable_always';

SELECT * FROM t_page_version_unavailable WHERE id = 1;

SET SESSION debug = '+d,innodb_page_version_unavailable_once';
SELECT * FROM t_page_version_unavailable WHERE id = 2;
SET SESSION debug = '-d,innodb_page_version_unavailable_once';

DROP TABLE t_page_version_unavailable;
```

- [ ] **Step 2: Generate the expected result**

Run the test once with result recording:

```bash
cd mysql-test
MTR_BINDIR=../build perl mysql-test-run.pl --suite=innodb page_version_unavailable --record
```

Expected: the test records result output and exits successfully. If `../build` does not exist in this fresh worktree, use the existing build directory from the main checkout only if it points at compatible sources; otherwise build before recording.

- [ ] **Step 3: Inspect the result file**

Open `mysql-test/suite/innodb/r/page_version_unavailable.result`. It must include:

```text
CREATE TABLE t_page_version_unavailable
...
ERROR HY000: Lock wait timeout exceeded; try restarting transaction
...
DROP TABLE t_page_version_unavailable
```

The exact SQL echo formatting is generated by MTR. Do not hand-edit unrelated result lines.

- [ ] **Step 4: Run the test without recording**

```bash
cd mysql-test
MTR_BINDIR=../build perl mysql-test-run.pl --suite=innodb page_version_unavailable
```

Expected: pass.

- [ ] **Step 5: Commit**

```bash
git add mysql-test/suite/innodb/t/page_version_unavailable.test mysql-test/suite/innodb/r/page_version_unavailable.result
git commit -m "test: cover unavailable foreground page reads"
```

---

### Task 9: Add Final Verification

**Files:**
- No new files. Verify the branch.

- [ ] **Step 1: Run targeted grep checks**

```bash
rg -n "DB_PAGE_VERSION_UNAVAILABLE" storage/innobase
rg -n "HA_ERR_LOCK_WAIT_TIMEOUT" storage/innobase/handler/ha_innodb.cc
```

Expected:

- `DB_PAGE_VERSION_UNAVAILABLE` appears in the enum, handler mapping, DBUG injection, buffer read cleanup, fetch propagation, and row search checks.
- The handler mapping returns `HA_ERR_LOCK_WAIT_TIMEOUT`.

- [ ] **Step 2: Run whitespace check**

```bash
git diff --check origin/8.0
```

Expected: no output.

- [ ] **Step 3: Run the focused MTR**

```bash
cd mysql-test
MTR_BINDIR=../build perl mysql-test-run.pl --suite=innodb page_version_unavailable
```

Expected: pass.

- [ ] **Step 4: Run a nearby baseline test**

```bash
cd mysql-test
MTR_BINDIR=../build perl mysql-test-run.pl --suite=innodb innodb
```

Expected: pass, or report existing environment/build failures before proceeding.

- [ ] **Step 5: Summarize residual scope**

Record in the final implementation summary that these paths remain follow-up work:

```text
read-ahead
background maintenance
recovery/redo
clone/import
DD/system tables
FTS/spatial/special indexes
off-page BLOB paths if not covered by row search
```

No commit is required for this task unless verification changes files.

---

## Self-Review Notes

- Spec coverage: The plan covers dedicated internal error, compatible 1205 mapping, bpage cleanup, bounded foreground retry, opt-in fetch propagation, row-search migration, DBUG injection, monitor counters, rate-limited warning logs, and MTR verification.
- Deliberate gaps: background/read-ahead/recovery/clone/import/DD/special-index behavior remains follow-up scope as requested.
- Type consistency: All new APIs use `dberr_t`, `page_id_t`, `page_size_t`, `buf_block_t`, `Page_fetch`, `ut::Location`, and `mtr_t`, matching existing InnoDB interfaces.
