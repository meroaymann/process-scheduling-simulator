
# Process Scheduling Simulator

## Overview

This project was developed as part of the Operating Systems
course at the German International University (GIU).

The project implements an Operating Systems simulator that
executes text-based programs using core OS concepts, including
process scheduling, memory management, process control,
and file input/output operations.

The simulator implements two CPU scheduling algorithms:
Round Robin (RR) and Shortest Job First (SJF).

## Project Objectives

- Simulate CPU scheduling and process execution.
- Implement Round Robin and Shortest Job First scheduling.
- Manage processes using a Ready Queue and Process Control
  Blocks (PCBs).
- Simulate memory management and file I/O operations.
- Monitor CPU activity and process transitions.
- Visualize CPU time allocation using Gantt charts.

## Scheduling Algorithms

### Round Robin (RR)

Implements time-based process scheduling using a fixed
time quantum of 2 clock cycles.

Processes are allocated CPU time according to their
position in the Ready Queue.

### Shortest Job First (SJF)

Implements process scheduling based on job execution length,
prioritizing shorter jobs.

## System Components

### Process Control Block (PCB)

Maintains process-related information required to manage
and track program execution.

### Ready Queue

Manages processes waiting to be scheduled for CPU execution.

### Memory Manager

Handles memory operations and variable storage during
program execution.

### Program Execution

Reads and executes instructions from text-based programs,
including:

- Variable assignments
- Arithmetic operations
- File reading
- File writing
- Print commands

## Key Features

- Round Robin scheduling with a time quantum of 2
- Shortest Job First scheduling
- Process execution and management
- Ready Queue management
- Process Control Blocks
- Memory management
- File input/output operations
- Clock cycle simulation
- CPU activity tracking
- Process transition monitoring
- Memory and queue state visualization
- Gantt chart visualization

## Execution Monitoring

The simulator displays system activity at every clock cycle,
including:

- Current CPU activity
- Process transitions
- Ready Queue state
- Memory state

## Scheduling Visualization

Gantt charts are generated for both scheduling algorithms
to demonstrate how CPU execution time is allocated
among processes.

## Key Concepts Applied

- Operating Systems
- CPU Scheduling
- Process Management
- Memory Management
- Process Control Blocks
- Queue Data Structures
- File Handling
- Scheduling Algorithms
- System Simulation

## Skills Developed

- Algorithm Implementation
- System-Level Programming
- Operating Systems Concepts
- Data Structures
- Logical Thinking
- Problem Solving

## Project Information

- University: German International University (GIU)
- Course: Operating Systems
- Duration: December 2023
- Project Type: Academic Project
