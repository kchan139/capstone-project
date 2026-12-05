# MRUNC - Go-based Container Runtime

A minimal container runtime built in Go, implementing core Linux containerization features.

> 🏆 Graded **9.54/10**, the highest in the cohort.

## Students
- Trần Đình Đăng Khoa (2211649)
- Nguyễn Hồ Phi Ưng (2252897)

## Advisor
Nguyễn An Khương (nakhuong@hcmut.edu.vn)

## Project Description
MRUNC is a simplified container runtime that demonstrates fundamental Linux containerization mechanisms including namespaces, cgroups v2 resource control, filesystem isolation via pivot_root, and basic security features with seccomp profiles.

## Why
 Runtimes like runc and crun isolate processes but don't watch what happens inside the container afterward. MRUNC integrates a **fanotify-based monitor** into the container lifecycle, blocking unauthorized filesystem changes without an external agent.

**Institution:** Ho Chi Minh City University of Technology - VNUHCM  
**Academic Year:** 2025-2026

## Docs
Full details: [`documentation/`](documentation/readme.md)
