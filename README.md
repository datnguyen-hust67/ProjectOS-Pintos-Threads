# BÀI TẬP LỚN HỆ ĐIỀU HÀNH: PINTOS - PROJECT 1 - THREADS
## Báo cáo chi tiết về cài đặt và các hàm đã chỉnh sửa

---
Họ và tên: Nguyễn Thành Đạt
MSSV: 20223688
---

---

## Mục lục

1. [Tổng quan](#1-tổng-quan-dự-án)
2. [Cấu trúc file đã chỉnh sửa](#2-cấu-trúc-file-đã-chỉnh-sửa)
3. [Task 1: Alarm Clock](#3-task-1-alarm-clock---tối-ưu-hóa-cơ-chế-điều-khiển-thời-gian)
4. [Task 2: Priority Donation](#4-task-2-priority-donation---điều-phối-ưu-tiên-và-quyên-góp-ưu-tiên)
5. [Task 3: MLFQS](#5-task-3-mlfqs---bộ-lập-lịch-phản-hồi-đa-cấp)
6. [Task 4: O(1) Scheduler](#6-task-4-o1-scheduler---tối-ưu-hóa-bộ-lập-lịch)
7. [Kết quả kiểm thử](#7-kết-quả-kiểm-thử)

---

## 1. Tổng quan dự án

### 1.1 Mô tả
Project 1 của Pintos tập trung vào việc cải thiện hệ thống quản lý luồng (thread management) với 3 task chính, trong đó em đã implement được 3 task đầu và phát triển thêm được 1 task số 4:

| Task | Tên | Mô tả |
|------|-----|-------|
| 1 | Alarm Clock | Loại bỏ busy waiting trong `timer_sleep()` |
| 2 | Priority Donation | Giải quyết vấn đề priority inversion |
| 3 | MLFQS | Bộ lập lịch BSD Scheduler |
| 4 | O(1) Scheduler | Tối ưu độ phức tạp scheduling |

### 1.2 Sơ đồ tổng quan

```
┌─────────────────────────────────────────────────────────────────┐
│                    PINTOS THREAD SYSTEM                         │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │  TASK 1     │    │  TASK 2     │    │  TASK 3     │         │
│  │ Alarm Clock │───▶│  Priority   │───▶│   MLFQS     │         │
│  │             │    │  Donation   │    │             │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
│         │                  │                  │                 │
│         └──────────────────┴──────────────────┘                 │
│                            │                                    │
│                            ▼                                    │
│                   ┌─────────────┐                               │
│                   │  TASK 4     │                               │
│                   │ O(1) Sched  │                               │
│                   └─────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Cấu trúc file đã chỉnh sửa

### 2.1 Danh sách file

| File | Đường dẫn | Mô tả |
|------|-----------|-------|
| `thread.h` | `src/threads/thread.h` | Định nghĩa cấu trúc thread |
| `thread.c` | `src/threads/thread.c` | Triển khai các hàm quản lý thread |
| `timer.c` | `src/devices/timer.c` | Xử lý timer và sleep |
| `synch.c` | `src/threads/synch.c` | Đồng bộ hóa (lock, semaphore) |
| `fixed-point.h` | `src/threads/fixed-point.h` | Số học fixed-point cho MLFQS |

### 2.2 Cấu trúc `struct thread` (thread.h)

```c
struct thread
  {
    /* ===== Thông tin cơ bản ===== */
    tid_t tid;                          /* Thread identifier */
    enum thread_status status;          /* Trạng thái: RUNNING/READY/BLOCKED/DYING */
    char name[16];                      /* Tên thread */
    uint8_t *stack;                     /* Con trỏ stack */
    
    /* ===== TASK 2: Priority Donation ===== */
    int priority;                       /* Priority hiệu dụng (có thể được donate) */
    int base_priority;                  /* Priority gốc (không thay đổi) */
    struct list locks_owned_list;       /* Danh sách locks đang giữ */
    struct lock *waiting_lock;          /* Lock đang chờ */
    
    /* ===== TASK 1: Alarm Clock ===== */
    struct list_elem sleep_elem;        /* Element trong sleep_list */
    int64_t wakeup_ticks;               /* Số ticks còn lại để thức */
    
    /* ===== TASK 3: MLFQS ===== */
    int nice;                           /* Giá trị nice (-20 đến +20) */
    int recent_cpu;                     /* CPU đã dùng gần đây (fixed-point) */
    
    /* ===== List elements ===== */
    struct list_elem allelem;           /* Element trong all_list */
    struct list_elem elem;              /* Element trong ready_list/waiters */
    
    unsigned magic;                     /* Phát hiện stack overflow */
  };
```

### 2.3 Cấu hình Task 4 O(1)

```c
/* Trong thread.h - Bật/tắt O(1) scheduler */
#define TASK4_O1 1  /* Chuyển thành 0 nếu muốn quay về dùng list thông thường */
```

---

## 3. Task 1: Alarm Clock - Tối ưu hóa cơ chế điều khiển thời gian

### 3.1 Vấn đề cần giải quyết

**Code gốc (Busy Waiting):**
```c
/* Code cũ - LÃNG PHÍ CPU */
void timer_sleep (int64_t ticks) {
    int64_t start = timer_ticks ();
    while (timer_elapsed (start) < ticks)
        thread_yield ();  // Lặp liên tục, chiếm CPU vô ích!
}
```

**Vấn đề:** Thread liên tục kiểm tra thời gian → lãng phí CPU.

### 3.2 Giải pháp: Blocking Sleep với Delta Encoding

**Ý tưởng:**
1. Thread muốn ngủ → đưa vào `sleep_list` và BLOCK
2. Dùng **Delta Encoding**: lưu chênh lệch thay vì thời gian tuyệt đối
3. Mỗi tick chỉ giảm 1 giá trị (thread đầu tiên)

### 3.3 Các hàm đã triển khai

#### 3.3.1 `timer_sleep()` - File: timer.c

```c
/* Cho thread ngủ trong khoảng TICKS timer ticks */
void
timer_sleep (int64_t ticks) 
{
  enum intr_level old_level;

  old_level = intr_disable ();  // Tắt interrupt để đảm bảo atomic
  thread_sleep (ticks);          // Gọi hàm ngủ thực sự
  intr_set_level (old_level);    // Bật lại interrupt
}
```

**Chức năng:**
- Tắt interrupt để đảm bảo thao tác atomic
- Gọi `thread_sleep()` để thực hiện việc ngủ
- Bật lại interrupt sau khi hoàn thành

---

#### 3.3.2 `thread_sleep()` - File: thread.c

```c
/* Đưa thread vào trạng thái ngủ, sẽ thức dậy sau ticks clock ticks */
void
thread_sleep (int64_t ticks)
{
  struct thread *cur = thread_current ();
  
  ASSERT (!intr_context ());           // Không gọi trong interrupt handler
  ASSERT (intr_get_level () == INTR_OFF);  // Interrupt phải đã tắt

  if (ticks > 0)
    {
      cur->wakeup_ticks = ticks;       // Lưu số ticks cần ngủ
      
      /* Chèn có thứ tự vào sleep_list với delta encoding */
      list_insert_ordered (&sleep_list, &cur->sleep_elem,
                           sleepers_tick_compare, NULL);
      
      thread_block();                   // BLOCK thread
    }
}
```

**Chức năng:**
- Lưu số ticks cần ngủ vào `wakeup_ticks`
- Chèn thread vào `sleep_list` theo thứ tự (dùng delta encoding)
- Block thread, chuyển CPU cho thread khác

---

#### 3.3.3 `sleepers_tick_compare()` - File: thread.c

```c
/* Hàm so sánh cho delta encoding trong sleep_list */
static bool
sleepers_tick_compare (const struct list_elem *a, const struct list_elem *b,
                       void *aux UNUSED)
{
  struct thread *to_sleep_thread;    // Thread mới muốn chèn
  struct thread *sleeping_thread;    // Thread đã trong list
    
  to_sleep_thread = list_entry (a, struct thread, sleep_elem);
  sleeping_thread = list_entry (b, struct thread, sleep_elem);
  
  if (to_sleep_thread->wakeup_ticks < sleeping_thread->wakeup_ticks)
    {
      /* Thread mới thức dậy TRƯỚC → giảm ticks của thread sau */
      sleeping_thread->wakeup_ticks -= to_sleep_thread->wakeup_ticks;
      return true;   // Chèn trước
    }
  else
    {
      /* Thread mới thức dậy SAU → giảm ticks của thread mới */
      to_sleep_thread->wakeup_ticks -= sleeping_thread->wakeup_ticks;
      return false;  // Tiếp tục duyệt
    }
}
```

**Chức năng:**
- Triển khai **Delta Encoding**: lưu chênh lệch thời gian
- Ví dụ: threads ngủ [30, 50, 80] ticks → lưu [30, 20, 30]
- Ưu điểm: Mỗi tick chỉ cần giảm 1 giá trị!

---

#### 3.3.4 `thread_tick()` - Phần đánh thức - File: thread.c

```c
void
thread_tick (void) 
{
  // ... code khác ...

  /* Đánh thức các thread đang ngủ */
  if (!list_empty (&sleep_list))
    {
      sleeping_thread = list_entry (list_front (&sleep_list),
                                    struct thread, sleep_elem);
      sleeping_thread->wakeup_ticks -= 1;  // Chỉ giảm thread đầu tiên!
      
      /* Duyệt và đánh thức tất cả thread có wakeup_ticks == 0 */
      for (e = list_begin (&sleep_list); e != list_end (&sleep_list); )
        {
          sleeping_thread = list_entry (e, struct thread, sleep_elem);
          if (sleeping_thread->wakeup_ticks > 0)
            break;  // Các thread sau chắc chắn > 0 (nhờ delta encoding)
          
          e = list_remove (e);              // Xóa khỏi sleep_list
          thread_unblock (sleeping_thread); // Đánh thức!
        }
    }
}
```

**Chức năng:**
- Mỗi timer tick (100 lần/giây), kiểm tra `sleep_list`
- Giảm `wakeup_ticks` của thread đầu tiên
- Đánh thức tất cả thread có `wakeup_ticks == 0`

### 3.4 Kết quả kiểm thử Task 1

![Task 1 - Alarm Multiple](results/task1_alarm_multiple.png)

**Test `alarm-multiple`:** Các thread ngủ với thời gian khác nhau và thức dậy đúng thứ tự.

---

## 4. Task 2: Priority Donation - Điều phối ưu tiên và quyên góp ưu tiên

### 4.1 Vấn đề Priority Inversion

```
Scenario:
- Thread H (priority 60) muốn Lock X
- Thread L (priority 20) đang giữ Lock X  
- Thread M (priority 40) sẵn sàng chạy

Vấn đề: H phải chờ cả M chạy xong, dù M không liên quan đến Lock X!

Timeline:
H: [████ BLOCKED ████████████████████████] [RUN]
M:       [████████ RUNNING ████████████]
L: [RUN] [BLOCKED]                   [RUN] [release]
```

### 4.2 Giải pháp: Priority Donation

Thread H "cho mượn" priority cho L → L có priority = 60 → M không thể preempt L.

### 4.3 Các hàm đã triển khai

#### 4.3.1 `thread_lock_will_wait()` - File: thread.c

```c
/* Được gọi khi thread sẽ chờ một lock. Thực hiện priority donation. */
void
thread_lock_will_wait (struct lock *lock)
{    
  struct thread *thread;
  int nesting;

  if (thread_mlfqs)    // MLFQS không dùng donation
    return;
  
  ASSERT (intr_get_level () == INTR_OFF);
  ASSERT (!intr_context ());
  ASSERT (lock != NULL);
  ASSERT (lock_get_holder (lock) != thread_current());
  ASSERT (!lock_in_thread_locks_owned_list (lock));

  thread = lock_get_holder (lock);  // Thread đang giữ lock
  nesting = 0;

  /* Duyệt theo chain donation (tối đa 8 level) */
  while (thread != NULL && nesting < PRI_MAX_DONATION_NESTING)
    {
      if (thread->status == THREAD_BLOCKED)
        {
          /* Thread đang blocked → tăng priority */
          maybe_raise_priority (thread, thread_current ()->priority);
          
          /* Nếu thread này cũng đang chờ lock khác → tiếp tục chain */
          if (thread->waiting_lock != NULL)
            thread = lock_get_holder (thread->waiting_lock);
          else
            thread = NULL;
        }
      else
        {
          /* Thread đang READY → tăng priority và sắp xếp lại */
          if (thread->status == THREAD_READY
              && maybe_raise_priority (thread, thread_current ()->priority))
            shuffle_ready_thread (thread);
          thread = NULL;
        }
      nesting++;
    }
  thread_current ()->waiting_lock = lock;  // Ghi nhớ lock đang chờ
}
```

**Chức năng:**
- Thực hiện **nested priority donation** (tối đa 8 level)
- Khi thread H chờ lock của L → donate priority cho L
- Nếu L cũng đang chờ lock → tiếp tục donate theo chain

---

#### 4.3.2 `thread_lock_acquired()` - File: thread.c

```c
/* Được gọi sau khi thread đã acquire lock thành công */
void
thread_lock_acquired (struct lock *lock)
{
  if (thread_mlfqs)
    return;
  
  ASSERT (intr_get_level () == INTR_OFF);
  ASSERT (!intr_context ());
  ASSERT (lock != NULL);
  ASSERT (lock_get_holder (lock) == thread_current());
  ASSERT (!lock_in_thread_locks_owned_list (lock));

  /* Thêm lock vào đầu danh sách (locks thường release theo thứ tự ngược) */
  list_push_front (&thread_current ()->locks_owned_list, &lock->elem);
  thread_current ()->waiting_lock = NULL;  // Không còn chờ lock nào
}
```

**Chức năng:**
- Thêm lock vào danh sách `locks_owned_list` của thread
- Xóa `waiting_lock` vì đã có lock

---

#### 4.3.3 `thread_lock_released()` - File: thread.c

```c
/* Được gọi sau khi thread release lock. Tính lại priority. */
void
thread_lock_released (struct lock *lock)
{
  struct list *locks_owned_list;
  struct list_elem *e;
  struct lock *owned_lock;
  struct thread *waiting_thread;
  int highest_waiting_priority;

  if (thread_mlfqs)
    return;

  ASSERT (intr_get_level () == INTR_OFF);
  ASSERT (lock != NULL);
  ASSERT (lock_get_holder (lock) != thread_current());
  ASSERT (lock_in_thread_locks_owned_list (lock));

  highest_waiting_priority = PRI_MIN;
  locks_owned_list = &thread_current ()->locks_owned_list;
  
  /* Duyệt tất cả locks còn giữ, tìm priority cao nhất trong waiters */
  for (e = list_begin (locks_owned_list); e != list_end (locks_owned_list); )
    {
      owned_lock = list_entry (e, struct lock, elem);
      if (lock == owned_lock)
        e = list_remove (e);  // Xóa lock vừa thả
      else
        {
          /* Tìm waiter có priority cao nhất */
          waiting_thread = lock_get_highest_priority_waiting_thread (owned_lock);
          if (waiting_thread != NULL
              && waiting_thread->priority > highest_waiting_priority)
            highest_waiting_priority = waiting_thread->priority;
          e = list_next (e);
        }
    }
    
  /* Hạ priority xuống (không thấp hơn base_priority) */
  maybe_lower_priority (thread_current(), highest_waiting_priority);
  maybe_yield_to_ready_thread ();  // Có thể cần nhường CPU
}
```

**Chức năng:**
- Xóa lock khỏi `locks_owned_list`
- Tính lại priority dựa trên các locks còn giữ
- Nhường CPU nếu có thread priority cao hơn

---

#### 4.3.4 `maybe_raise_priority()` - File: thread.c

```c
/* Tăng priority của thread nếu priority mới cao hơn */
static bool 
maybe_raise_priority (struct thread *thread, int priority)
{
  if (priority > thread->priority)
    {
      thread->priority = priority;
      return true;   // Đã tăng
    }
  return false;      // Không cần tăng
}
```

---

#### 4.3.5 `maybe_lower_priority()` - File: thread.c

```c
/* Hạ priority, nhưng không thấp hơn base_priority */
static void
maybe_lower_priority (struct thread *thread, int priority)
{
  ASSERT (priority <= thread->priority);
  
  if (priority < thread->base_priority)
    thread->priority = thread->base_priority;  // Giữ base
  else
    thread->priority = priority;
}
```

---

#### 4.3.6 `thread_set_priority()` - File: thread.c

```c
/* Set priority mới cho thread hiện tại */
void
thread_set_priority (int new_priority) 
{
  enum intr_level old_level;

  new_priority = trim_priority (new_priority);  // Giới hạn 0-63
  old_level = intr_disable ();
  
  /* Chỉ thay đổi effective priority nếu:
     - Không có donation (base == effective)
     - Hoặc priority mới cao hơn effective */
  if (thread_current ()->base_priority == thread_current ()->priority
      || new_priority > thread_current ()->priority)
    thread_current ()->priority = new_priority;
    
  thread_current ()->base_priority = new_priority;
  maybe_yield_to_ready_thread ();  // Có thể cần nhường CPU
  intr_set_level (old_level);
}
```

---

#### 4.3.7 `lock_acquire()` - File: synch.c

```c
/* Acquire lock, thực hiện priority donation nếu cần */
void
lock_acquire (struct lock *lock)
{
  enum intr_level old_level;
    
  ASSERT (lock != NULL);
  ASSERT (!intr_context ());
  ASSERT (!lock_held_by_current_thread (lock));

  old_level = intr_disable ();
  
  if (!sema_try_down (&lock->semaphore))
    {
      /* Lock đang bị giữ → thực hiện donation và chờ */
      thread_lock_will_wait (lock);
      sema_down (&lock->semaphore);
    }
    
  lock->holder = thread_current ();
  thread_lock_acquired (lock);  // Thêm vào locks_owned_list
  intr_set_level (old_level);
}
```

---

#### 4.3.8 `lock_release()` - File: synch.c

```c
/* Release lock và tính lại priority */
void
lock_release (struct lock *lock) 
{
  enum intr_level old_level;
    
  ASSERT (lock != NULL);
  ASSERT (lock_held_by_current_thread (lock));

  old_level = intr_disable ();
  lock->holder = NULL;
  sema_up (&lock->semaphore);      // Đánh thức waiter
  thread_lock_released (lock);     // Tính lại priority
  intr_set_level (old_level);
}
```

### 4.4 Kết quả kiểm thử Task 2

#### Test `priority-donate-multiple`:
![Task 2 - Donate Multiple](results/task2_donate_multiple.png)

#### Test `priority-donate-chain`:
![Task 2 - Donate Chain](results/task2_donate_chain.png)

#### Test `priority-change`:
![Task 2 - Priority Change](results/task2_priority_change.png)

#### Test `priority-preempt`:
![Task 2 - Priority Preempt](results/task2_priority_preempt.png)

---

## 5. Task 3: MLFQS - Bộ lập lịch phản hồi đa cấp

### 5.1 Mô tả MLFQS (BSD Scheduler)

MLFQS tự động điều chỉnh priority dựa trên hành vi thread:
- Thread CPU-intensive → giảm priority
- Thread I/O-bound → giữ priority cao
- Đảm bảo công bằng, tránh starvation

### 5.2 Công thức BSD Scheduler

```
priority = PRI_MAX - (recent_cpu / 4) - (nice * 2)

recent_cpu = (2 * load_avg) / (2 * load_avg + 1) * recent_cpu + nice

load_avg = (59/60) * load_avg + (1/60) * ready_threads
```

### 5.3 Fixed-Point Arithmetic (fixed-point.h)

```c
#ifndef THREADS_FIXED_POINT_H
#define THREADS_FIXED_POINT_H

#define Q 14                              // Số bit phần thập phân
#define F (1 << Q)                        // = 16384

/* Chuyển đổi integer ↔ fixed-point */
#define INT_TO_FP(n) ((n) << Q)           // n * 16384
#define FP_TO_INT(x) ((x) >> Q)           // x / 16384 (làm tròn xuống)

/* Làm tròn đến số nguyên gần nhất */
#define FP_TO_NEAREST_INT(x) ((x) >= 0  ? FP_TO_INT((x) + (F >> 1)) : \
                              FP_TO_INT((x) - (F >> 1)))

/* Phép nhân và chia fixed-point */
#define FP_MUL(x, y) ((int) ((((int64_t) (x)) * (y)) >> Q))
#define FP_DIV(x, y) ((int) ((((int64_t) (x)) << Q) / (y)))

#endif  /* threads/fixed-point.h */
```

**Giải thích:**
- Biểu diễn số thực bằng số nguyên 32-bit
- 17 bits phần nguyên + 14 bits phần thập phân
- Tránh dùng floating-point trong kernel

### 5.4 Các hàm đã triển khai

#### 5.4.1 `thread_tick()` - Phần MLFQS - File: thread.c

```c
void
thread_tick (void) 
{
  struct thread *t = thread_current ();
  bool is_idle_thread = (t == idle_thread);
  int ready_threads;
  bool update_load_and_cpu;

  // ... cập nhật statistics ...

  if (thread_mlfqs)
    {
      /* 1. Tăng recent_cpu của thread đang chạy (mỗi tick) */
      if (!is_idle_thread)
        t->recent_cpu += INT_TO_FP(1);
      
      /* 2. Mỗi 4 ticks: cập nhật priority */
      if (timer_ticks () % PRIORITY_FREQ == 0)   // PRIORITY_FREQ = 4
        {
          /* 3. Mỗi giây (100 ticks): cập nhật load_avg và recent_cpu */
          update_load_and_cpu = (timer_ticks () % TIMER_FREQ == 0);
          
          if (update_load_and_cpu)
            {
              /* Đếm số thread ready */
              ready_threads = is_idle_thread ? 0 : 1;
              #if TASK4_O1
                  int count = 0;
                  for (int i = 0; i < 64; i++)
                      count += list_size(&ready_levels[i]);
                  ready_threads += count;
              #else
                  ready_threads += list_size (&ready_list);
              #endif
              
              /* load_avg = (59/60) * load_avg + (1/60) * ready_threads */
              load_avg = FP_MUL(INT_TO_FP(59) / 60, load_avg)
                + INT_TO_FP(1) / 60 * ready_threads;
            }
          
          /* Cập nhật priority cho TẤT CẢ threads */
          thread_foreach (update_priority_and_cpu, &update_load_and_cpu);
          
          intr_yield_on_return ();  // Đánh dấu cần yield
        }
    }
  else if (++thread_ticks >= TIME_SLICE)
    intr_yield_on_return ();

  // ... đánh thức sleeping threads ...
}
```

---

#### 5.4.2 `update_priority_and_cpu()` - File: thread.c

```c
/* Cập nhật recent_cpu và priority của thread */
static void
update_priority_and_cpu(struct thread *t, void *aux)
{
  bool update_cpu = *((bool *) aux);

  if (t == idle_thread)
    return;  // Không cập nhật idle thread
  
  if (update_cpu)
    /* recent_cpu = (2*load_avg)/(2*load_avg+1) * recent_cpu + nice */
    t->recent_cpu = FP_MUL(FP_DIV(load_avg * 2, load_avg * 2 + INT_TO_FP(1)),
                           t->recent_cpu) + INT_TO_FP(t->nice);
  
  update_priority (t);
}
```

---

#### 5.4.3 `update_priority()` - File: thread.c

```c
/* Tính lại priority theo công thức BSD */
static void
update_priority (struct thread *t)
{
  /* priority = PRI_MAX - (recent_cpu / 4) - (nice * 2) */
  t->priority = trim_priority (FP_TO_INT(INT_TO_FP(PRI_MAX)
                                         - t->recent_cpu / 4
                                         - INT_TO_FP(t->nice * 2)));
}
```

---

#### 5.4.4 `thread_set_nice()` - File: thread.c

```c
/* Set giá trị nice và cập nhật priority */
void
thread_set_nice (int nice) 
{
  enum intr_level old_level;

  /* Giới hạn nice trong khoảng -20 đến +20 */
  if (nice > NICE_MAX)
    nice = NICE_MAX;
  if (nice < NICE_MIN)
    nice = NICE_MIN;
    
  old_level = intr_disable ();
  thread_current ()->nice = nice;
  update_priority (thread_current ());  // Tính lại priority
  maybe_yield_to_ready_thread ();       // Có thể cần nhường CPU
  intr_set_level (old_level);
}
```

---

#### 5.4.5 `thread_get_load_avg()` - File: thread.c

```c
/* Trả về 100 * load_avg (để tránh số thập phân) */
int
thread_get_load_avg (void) 
{
  enum intr_level old_level;
  int current_load_avg;
    
  old_level = intr_disable ();
  current_load_avg = FP_TO_NEAREST_INT(load_avg * 100);
  intr_set_level (old_level);

  return current_load_avg;
}
```

---

#### 5.4.6 `thread_get_recent_cpu()` - File: thread.c

```c
/* Trả về 100 * recent_cpu của thread hiện tại */
int
thread_get_recent_cpu (void) 
{
  enum intr_level old_level;
  int current_recent_cpu;
    
  old_level = intr_disable ();
  current_recent_cpu = FP_TO_NEAREST_INT(thread_current ()->recent_cpu * 100);
  intr_set_level (old_level);

  return current_recent_cpu;
}
```

### 5.5 Kết quả kiểm thử Task 3

#### Test `mlfqs-fair-2`:
![Task 3 - MLFQS Fair](results/task3_mlfqs_fair.png)

#### Test `mlfqs-nice-10`:
![Task 3 - MLFQS Nice](results/task3_mlfqs_nice.png)

---

## 6. Task 4: O(1) Scheduler - Tối ưu hóa bộ lập lịch

### 6.1 Vấn đề với O(N) Scheduler

**Code gốc:**
```c
static struct list ready_list;  // Một list duy nhất

// Khi unblock: O(N) insertion
list_insert_ordered (&ready_list, &t->elem, thread_priority_compare, NULL);
```

**Vấn đề:** Chèn có thứ tự cần duyệt list → O(N).

### 6.2 Giải pháp: 64 Queues + Bitmap

```c
#if TASK4_O1
static struct list ready_levels[64];  // 64 queues cho 64 priority levels
static uint64_t priority_bitmap;      // Bitmap đánh dấu queue có thread
#else
static struct list ready_list;        // Code cũ
#endif
```

**Minh họa:**

```
priority_bitmap: 0b...0100_0010_0001  (có thread ở priority 0, 5, 10)

ready_levels[64]:
┌─────────────────────────────────────────────────────────┐
│ [63]: empty                                             │
│ ...                                                     │
│ [10]: [Thread A] → [Thread B]     (priority 10)        │
│ ...                                                     │
│ [5]:  [Thread C]                  (priority 5)         │
│ ...                                                     │
│ [0]:  [Thread D] → [Thread E]     (priority 0)         │
└─────────────────────────────────────────────────────────┘
```

### 6.3 Các hàm đã triển khai

#### 6.3.1 `thread_init()` - Khởi tạo - File: thread.c

```c
void
thread_init (void) 
{
  ASSERT (intr_get_level () == INTR_OFF);

  lock_init (&tid_lock);
  
  #if TASK4_O1
    priority_bitmap = 0;                    // Tất cả bit = 0
    for (int i = 0; i < 64; i++)
      list_init (&ready_levels[i]);         // Khởi tạo 64 queues
  #else
    list_init (&ready_list);
  #endif
  
  list_init (&all_list);
  list_init (&sleep_list);

  // ... khởi tạo initial_thread ...
}
```

---

#### 6.3.2 `thread_unblock()` - File: thread.c

```c
void
thread_unblock (struct thread *t) 
{
  enum intr_level old_level;

  ASSERT (is_thread (t));

  old_level = intr_disable ();
  ASSERT (t->status == THREAD_BLOCKED);

  /* --- TASK 4: Thêm thread vào Ready --- */
#if TASK4_O1
  /* O(1): Thêm vào cuối queue tương ứng */
  list_push_back (&ready_levels[t->priority], &t->elem);
  /* Bật bit tương ứng trong bitmap */
  priority_bitmap |= (1ULL << t->priority);
#else
  /* O(N): Chèn có thứ tự */
  list_insert_ordered (&ready_list, &t->elem, thread_priority_compare, NULL);
#endif

  t->status = THREAD_READY;      
  maybe_yield_to_ready_thread ();
  intr_set_level (old_level);
}
```

**Độ phức tạp:** O(1) thay vì O(N).

---

#### 6.3.3 `thread_yield()` - File: thread.c

```c
void
thread_yield (void) 
{
  struct thread *cur = thread_current ();
  enum intr_level old_level;
  
  ASSERT (!intr_context ());

  old_level = intr_disable ();
  
  if (cur != idle_thread) 
    {
#if TASK4_O1
      /* O(1): Thêm vào cuối queue */
      list_push_back (&ready_levels[cur->priority], &cur->elem);
      priority_bitmap |= (1ULL << cur->priority);
#else
      /* O(N): Chèn có thứ tự */
      list_insert_ordered (&ready_list, &cur->elem, thread_priority_compare, NULL);
#endif
    }

  cur->status = THREAD_READY;
  schedule ();
  intr_set_level (old_level);
}
```

---

#### 6.3.4 `next_thread_to_run()` - File: thread.c

```c
/* Chọn thread tiếp theo để chạy */
static struct thread *
next_thread_to_run (void) 
{
#if TASK4_O1
  if (priority_bitmap == 0)
    return idle_thread;  // Không có thread nào ready

  /* Tìm priority cao nhất có thread (O(1) với __builtin_clzll) */
  int max_prio = 63 - __builtin_clzll (priority_bitmap);
  
  struct list *l = &ready_levels[max_prio];
  struct thread *t = list_entry (list_pop_front (l), struct thread, elem);

  /* Nếu queue rỗng, tắt bit tương ứng */
  if (list_empty (l))
    priority_bitmap &= ~(1ULL << max_prio);

  return t;
#else
  if (list_empty (&ready_list))
    return idle_thread;
  return list_entry (list_pop_front (&ready_list), struct thread, elem);
#endif
}
```

**Giải thích `__builtin_clzll`:**
- Count Leading Zeros Long Long
- Đếm số bit 0 từ đầu (MSB)
- Ví dụ: `0b0001...` → clz = 3 → max_prio = 63 - 3 = 60
- **Là hardware instruction, chạy trong O(1)!**

---

#### 6.3.5 `maybe_yield_to_ready_thread()` - File: thread.c

```c
/* Kiểm tra có cần nhường CPU không */
static void
maybe_yield_to_ready_thread (void)
{
  ASSERT (intr_get_level () == INTR_OFF);

#if TASK4_O1
  if (priority_bitmap != 0) 
    {
      /* Tìm priority cao nhất hiện có (O(1)) */
      int max_prio = 63 - __builtin_clzll (priority_bitmap);

      /* Nếu có thread priority cao hơn → yield */
      if (thread_current ()->priority < max_prio)
        {
          if (intr_context ())
            intr_yield_on_return ();
          else
            thread_yield ();
        }
    }
#else
  if (!list_empty (&ready_list)
      && thread_current ()->priority
      < list_entry (list_begin (&ready_list), struct thread, elem)->priority)
    {
      if (intr_context ())
        intr_yield_on_return ();
      else
        thread_yield ();
    }
#endif
}
```

---

#### 6.3.6 `shuffle_ready_thread()` - File: thread.c

```c
/* Di chuyển thread trong ready queue sau khi priority thay đổi */
static void
shuffle_ready_thread (struct thread *thread)
{
  ASSERT (intr_get_level () == INTR_OFF);
  ASSERT (!intr_context ());
  ASSERT (thread->status == THREAD_READY);

  list_remove(&thread->elem);
  
  #if TASK4_O1
    list_push_back (&ready_levels[thread->priority], &thread->elem);
    priority_bitmap |= (1ULL << thread->priority);
  #else
    list_insert_ordered (&ready_list, &thread->elem, thread_priority_compare, NULL);
  #endif
}
```

### 6.4 Bảng so sánh độ phức tạp

| Operation | O(N) Scheduler | O(1) Scheduler |
|-----------|----------------|----------------|
| Insert thread | O(N) | **O(1)** |
| Find highest priority | O(1) | **O(1)** |
| Remove thread | O(1) | **O(1)** |

### 6.5 Kết quả kiểm thử Task 4

#### Test `mlfqs-fair-2 - O(n)`:
![Task 4 - MLFQS Fair - O(n)](results/task4_mlfqs_fair_On.png)

#### Test `mlfqs-fair-2 - O(1)`:
![Task 4 - MLFQS Fair - O(1)](results/task4_mlfqs_fair_O1.png)

**Điểm khác nhau giữa khi sử dụng thuật toán Bitmap đưa về độ phức tạp O(1):**
- Kết quả thực nghiệm từ bài test mlfqs-fair-2 giữa hai phiên bản O(n) và O(1)
- Trong phiên bản O(n), tổng thời gian thực thi của nhân là 3027 ticks, trong khi phiên bản O(1) chỉ tiêu tốn 3026 ticks. 
- Khi n rất lớn, khoảng cách 1 ticks này sẽ tăng lên rất lớn
---

## 7. Kết quả kiểm thử

### 7.1 Tổng hợp kết quả

| Task | Test | Kết quả |
|------|------|---------|
| 1 | alarm-multiple | ✅ PASS |
| 2 | priority-donate-multiple | ✅ PASS |
| 2 | priority-donate-chain | ✅ PASS |
| 2 | priority-change | ✅ PASS |
| 3 | mlfqs-fair-2 | ✅ PASS |
| 3 | mlfqs-nice-10 | ✅ PASS |
| 4 | (integrated với Task 1-3) | ✅ PASS |

### 7.2 Cách chạy test

```bash
# Build project
cd pintos/src/threads
make

# Chạy test cụ thể
cd build
pintos --qemu -- run alarm-multiple
pintos --qemu -- run priority-donate-chain
pintos --qemu -mlfqs -- run mlfqs-nice-10

# Chạy tất cả tests
make check
```

---

## Tổng kết

Trong bài tập lớn này, em đã làm được các nhiệm vụ để cải thiện so với hệ điều hành pintos gốc:

1. **Task 1:** Loại bỏ busy waiting, triển khai blocking sleep với delta encoding
2. **Task 2:** Giải quyết priority inversion bằng nested priority donation
3. **Task 3:** Triển khai BSD MLFQS scheduler với fixed-point arithmetic
4. **Task 4:** Tối ưu scheduler từ O(N) xuống O(1) với bitmap và 64 queues
