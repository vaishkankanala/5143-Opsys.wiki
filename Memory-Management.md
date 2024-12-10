# Memory Management

<img src="https://github.com/user-attachments/assets/4a82c96c-0ee6-4e4d-9273-4a66f27774e0" width="400" />

## Core Concepts
- **Logical vs. Physical Address**: The transformation of virtual addresses used by programs into physical addresses in memory.
- **Paging**: The method of dividing memory into fixed-sized blocks called pages, allowing non-contiguous allocation.
- **Segmentation**: Divides memory into segments of varying sizes, such as code, data, and stack.

---

## Page Replacement Algorithms  
1. **First-In, First-Out (FIFO)**: Replaces the oldest page in memory.
2. **Least Recently Used (LRU)**: Replaces the least recently accessed page.
3. **Optimal Page Replacement**: Replaces the page that will not be used for the longest period of time.
4. **Clock Algorithm**: A more efficient approximation of LRU.

---

## Memory Issues  
- **Fragmentation**:
  - Internal: Space wasted within allocated blocks.
  - External: Space wasted between allocated blocks.
- **Thrashing**: A condition where excessive paging leads to a significant drop in system performance.

---