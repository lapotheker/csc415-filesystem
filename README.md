# FAT-Based File System Implementation
## A custom file system implementation in C featuring Volume Control Block (VCB), File Allocation Table (FAT), and hierarchical directory structures.

This project implements a FAT-based file system from scratch in C, demonstrating low-level systems programming and data structure design. The file system manages 19,531 blocks of 512 bytes each, supporting hierarchical directories, file creation/deletion, and efficient block allocation.
### Features
* **Volume Control Block (VCB)** : Centralized metadata management with signature verification
* **File Allocation Table (FAT)** : Linked-list based block allocation and free space tracking
* **Hierarchical Directories** : Support for nested directory structures with "." and ".." entries
* **Block Allocation** : Efficient first-fit allocation algorithm with edge case handling
* **Metadata Tracking** : File attributes including timestamps, size, and directory flags
* **Hexdump Analysis** : Verification tools for data integrity and structure validation
* **Error Handling** : Robust edge case management for allocation failures

### License
This project was developed as part of CSC 415 coursework at San Francisco State University.

### Acknowledgments
* San Francisco State University Computer Science Department
* CSC 415 - Operating Systems Course
* Professor guidance and team collaboration
