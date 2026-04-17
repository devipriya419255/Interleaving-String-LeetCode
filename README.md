# Interleaving-String-LeetCode

"C implementation of LeetCode #97: Interleaving String. Optimized with 1D Dynamic Programming to achieve $O(\text{s2.length})$ space complexity."

## 🧩 LeetCode 97: Interleaving String (C Solution)

An efficient DP-based approach to verify if a third string is formed by interleaving two other strings while maintaining the relative order of characters.

## 📖 Problem Description

Given strings `s1`, `s2`, and `s3`, find whether `s3` is formed by an interleaving of `s1` and `s2`.

### Example
- **Input:** `s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"`
- **Output:** `true`
- **Explanation:** `s3` can be obtained by interleaving parts of `s1` and `s2`.

## 🛠️ Technical Approach

The solution uses **Dynamic Programming** with space optimization:
1. **Base Case Check**: If `len(s1) + len(s2) != len(s3)`, it is mathematically impossible; return `false`.
2. **State Compression**: Instead of a 2D table `dp[n1+1][n2+1]`, we use a 1D array `dp[n2+1]`. 
3. **Transition**:
   - `dp[j]` from the *previous* outer loop iteration represents using `s1[i-1]`.
   - `dp[j-1]` from the *current* inner loop iteration represents using `s2[j-1]`.
4. **Boolean Logic**: For each character in `s3`, we check if it matches the current character of `s1` (and the previous path was valid) OR matches the current character of `s2`.

## 📊 Complexity Analysis

- **Time Complexity:** $O(M \times N)$ — Where $M$ and $N$ are lengths of `s1` and `s2`.
- **Space Complexity:** $O(N)$ — Optimized down from $O(M \times N)$ by using a rolling 1D array.

## 🚀 How to Run

1. Save as `interleave.c`.
2. Compile:
   ```bash
   gcc -O3 interleave.c -o interleave
