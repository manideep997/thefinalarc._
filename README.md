# LeetCode Auto-Commit Bot

This repository is connected to LeetCode. Whenever you solve a problem, a GitHub Action automatically detects it and commits it with the commit message set to the question name and number (e.g. `1. Two Sum`).

<!-- LEETCODE_START -->
### 📊 My Solved Problems (45)

| Problem ID | Title | Difficulty | Language | Date Solved |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Two Sum | 🟢 Easy | `python` | 2026-07-02 |
| 2 | Add Two Numbers | 🟡 Medium | `python` | 2026-07-11 |
| 3 | Longest Substring Without Repeating Characters | 🟡 Medium | `python` | 2026-08-31 |
| 7 | Reverse Integer | 🟡 Medium | `java` | 2026-12-01 |
| 9 | Palindrome Number | 🟢 Easy | `java` | 2026-12-02 |
| 11 | Container With Most Water | 🟡 Medium | `java` | 2026-09-02 |
| 19 | Remove Nth Node From End of List | 🟡 Medium | `python` | 2026-07-22 |
| 21 | Merge Two Sorted Lists | 🟢 Easy | `python` | 2026-07-06 |
| 25 | Reverse Nodes in k-Group | 🔴 Hard | `python` | 2026-08-02 |
| 26 | Remove Duplicates from Sorted Array | 🟢 Easy | `java` | 2026-12-08 |
| 27 | Remove Element | 🟢 Easy | `java` | 2026-12-04 |
| 121 | Best Time to Buy and Sell Stock | 🟢 Easy | `java` | 2026-12-15 |
| 136 | Single Number | 🟢 Easy | `java` | 2026-12-30 |
| 141 | Linked List Cycle | 🟢 Easy | `python` | 2026-07-13 |
| 143 | Reorder List | 🟡 Medium | `python` | 2026-07-31 |
| 169 | Majority Element | 🟢 Easy | `java` | 2026-12-24 |
| 189 | Rotate Array | 🟡 Medium | `java` | 2026-12-09 |
| 202 | Happy Number | 🟢 Easy | `java` | 2026-12-28 |
| 206 | Reverse Linked List | 🟢 Easy | `python` | 2026-07-13 |
| 209 | Minimum Size Subarray Sum | 🟡 Medium | `python` | 2026-08-28 |
| 215 | Kth Largest Element in an Array | 🟡 Medium | `java` | 2027-01-01 |
| 217 | Contains Duplicate | 🟢 Easy | `java` | 2026-12-16 |
| 219 | Contains Duplicate II | 🟢 Easy | `java` | 2026-12-28 |
| 234 | Palindrome Linked List | 🟢 Easy | `python` | 2026-07-18 |
| 242 | Valid Anagram | 🟢 Easy | `java` | 2026-12-26 |
| 258 | Add Digits | 🟢 Easy | `java` | 2026-12-01 |
| 283 | Move Zeroes | 🟢 Easy | `java` | 2026-12-09 |
| 303 | Range Sum Query - Immutable | 🟢 Easy | `python` | 2026-08-31 |
| 344 | Reverse String | 🟢 Easy | `java` | 2026-12-04 |
| 349 | Intersection of Two Arrays | 🟢 Easy | `java` | 2026-12-28 |
| 485 | Max Consecutive Ones | 🟢 Easy | `java` | 2026-12-15 |
| 509 | Fibonacci Number | 🟢 Easy | `java` | 2026-11-30 |
| 560 | Subarray Sum Equals K | 🟡 Medium | `python` | 2026-08-31 |
| 643 | Maximum Average Subarray I | 🟢 Easy | `python` | 2026-08-28 |
| 876 | Middle of the Linked List | 🟢 Easy | `python` | 2026-07-30 |
| 896 | Monotonic Array | 🟢 Easy | `java` | 2026-12-08 |
| 912 | Sort an Array | 🟡 Medium | `java` | 2026-12-31 |
| 1207 | Unique Number of Occurrences | 🟢 Easy | `java` | 2026-12-17 |
| 1295 | Find Numbers with Even Number of Digits | 🟢 Easy | `python3` | 2026-02-18 |
| 1342 | Number of Steps to Reduce a Number to Zero | 🟢 Easy | `java` | 2026-12-03 |
| 1480 | Running Sum of 1d Array | 🟢 Easy | `java` | 2026-12-03 |
| 1672 | Richest Customer Wealth | 🟢 Easy | `java` | 2026-12-03 |
| 1752 | Check if Array Is Sorted and Rotated | 🟢 Easy | `java` | 2026-12-08 |
| 3978 | Unique Middle Element | 🟢 Easy | `java` | 2026-07-22 |
| 3992 | Rearrange String to Avoid Character Pair | 🟢 Easy | `java` | 2026-07-21 |

*Last synced on: Fri, 01 Jan 2027 19:19:55 GMT*
<!-- LEETCODE_END -->

## 🚀 Setup Instructions

1. **Configure your Username**:
   - Open `.github/workflows/leetcode-sync.yml` and replace the `LEETCODE_USERNAME` environment variable with your LeetCode username.

2. **Enable Write Permissions**:
   - Go to your repository settings on GitHub: **Settings -> Actions -> General**.
   - Scroll down to **Workflow permissions**.
   - Select **Read and write permissions** and click **Save**. This allows the action to commit statistics updates back to your repository.

3. **Trigger the First Run**:
   - Go to the **Actions** tab in your GitHub repository.
   - Click on the **Sync LeetCode Stats** workflow.
   - Click **Run workflow** -> **Run workflow** to trigger it manually. It will run automatically every few hours to capture new solved problems!
