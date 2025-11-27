# 📘 Queue Implementation in Python

This project contains a simple and clean implementation of a **Queue**
data structure using Python.\
A Queue works on **FIFO (First In, First Out)** principle, where the
first inserted element is the first one to be removed.

------------------------------------------------------------------------

## 🚀 Features

-   `enqueue(value)` -- Add an element to the queue\
-   `dequeue()` -- Remove and return the front element\
-   `front()` -- View the front element without removing it\
-   `is_empty()` -- Check if the queue is empty\
-   `size()` -- Return the current size of the queue\
-   Two versions implemented:
    -   Queue using **Python list**
    -   Queue using **collections.deque** for O(1) dequeue

------------------------------------------------------------------------

## 📂 Code

### **Queue Using Python List**

    class Queue:
        def __init__(self):
            self.queue = []

        def enqueue(self, value):
            self.queue.append(value)

        def dequeue(self):
            if self.is_empty():
                return None
            return self.queue.pop(0)

        def front(self):
            if self.is_empty():
                return None
            return self.queue[0]

        def is_empty(self):
            return len(self.queue) == 0

        def size(self):
            return len(self.queue)

------------------------------------------------------------------------

### **Optimized Queue (Using deque)**

    from collections import deque

    class Queue:
        def __init__(self):
            self.queue = deque()

        def enqueue(self, value):
            self.queue.append(value)

        def dequeue(self):
            if not self.queue:
                return None
            return self.queue.popleft()

        def front(self):
            return self.queue[0] if self.queue else None

        def is_empty(self):
            return len(self.queue) == 0

        def size(self):
            return len(self.queue)

------------------------------------------------------------------------

## 🧪 Example Usage

    q = Queue()
    q.enqueue(10)
    q.enqueue(20)
    q.enqueue(30)

    print(q.front())    # 10
    print(q.dequeue())  # 10
    print(q.dequeue())  # 20
    print(q.size())     # 1
    print(q.is_empty()) # False

------------------------------------------------------------------------

## 📦 How to Run

1.  Clone the repository\
2.  Add the queue code into a `queue.py` file\
3.  Run your test file or interactive Python shell


    python queue.py

------------------------------------------------------------------------

## 📄 License

This project is free to use for learning, practice, and interview
preparation.
