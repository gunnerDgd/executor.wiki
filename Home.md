# Execution Library

## 1. Introduction
 "Executor" is library that performs kernel-independent context switching, branch (similar with thread) management and priority - based scheduling. Without kernel scheduler - dependent sleeps and blocking we can boost I/O operation performance and minimize delay between lock-acquire thread and lock-release thread. 

## 2. Components
### * execution::executor 
Basic Executor based on default branch and context. Context is based on gunnerDgd/context library built with C++ and NASM.
### * execution::branch 
Basic Execution Branch works similar with thread. Every branch - executed function must set its first parameter as "Branch Handle" defined in execution::basic_execution_branch. 

## 3. What is based on
* "Context" Library
* (Windows / Linux Both) NASM Assembler
* (In Windows) VirtualAlloc() / VirtualFree()
* (In Linux) mmap() / munmap()