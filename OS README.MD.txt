Library Rush — Night Study Mood

Readers-Writers Problem Using Synchronization Techniques

Project Overview
This project demonstrates the Readers-Writers problem in operating systems using Python threading and pygame.
It provides an interactive game-like simulation where multiple readers and writers try to access a shared resource (library table). The simulation visualizes:
Concurrent reading by multiple readers.
Exclusive writing by a single writer at a time.
Violations when concurrency rules are not followed.
Real-time scoring, session tracking, and Gantt timeline of operations.


Libraries Used
pygame — for graphics, animation, and sound.

threading — to simulate concurrent readers and writers.

time — for delays, timers, and session tracking.

random — for confetti effects and neon animation randomness.

os — for loading external images and sounds.

math — for animations and smooth transitions.

collections.deque — for storing operation logs (Gantt timeline).

Solution / How Implemented

Readers can access the shared resource simultaneously if no writer is writing.

Writers get exclusive access; they cannot write if any reader or another writer is active.

Synchronization is handled using a threading lock (sync_lock) to prevent race conditions.

Violations occur if concurrency rules are broken; a penalty is applied, and a visual flash appears.

Animations:

Readers/Writers slide toward the table when active.

Neon gradient background and confetti effects on successful operations.

Gantt Timeline tracks all read/write operations over time.

Scoring rewards correct operations and penalizes violations.