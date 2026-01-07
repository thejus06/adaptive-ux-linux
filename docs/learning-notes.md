#Learning Notes

## Day 1: User Space vs Kernel Space

The Adaptive UX System for Linux is implemented entirely in user space. It runs as a background daemon and does not require kernel-level access.

Kernel space handles hardware, memory, and CPU scheduling. Modifying kernel space can affect system stability and security.

This project uses user-space mechanisms and official system inferences to adapt the desktop experience safely and portably.
