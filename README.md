/**
 * PT 101 - Final Project | Topic 2: Page Replacement Algorithm Simulator
 *
 * Algorithms : FIFO, LRU (Least Recently Used), OPTIMAL
 * Compatible : Java 8 or newer
 *
 * Run GUI  : java PageReplacementSimulator
 * Run tests: java PageReplacementSimulator --test
 *
 * Replacement rules (state these during the demo):
 *   FIFO    - replace the page that has been in memory the longest.
 *   LRU     - replace the page whose most recent use is the oldest.
 *   OPTIMAL - replace the page whose next use is farthest in the future;
 *             a page that is never used again is replaced first
 *             (ties: the lowest-numbered frame).
 *
 * File layout:
 *   1. Core logic   (algorithms, no GUI)  - simulate(), victim selectors
 *   2. Input parsing and validation
 *   3. GUI          (main window, result panels, comparison panel)
 *   4. Self-test and main()
 */
