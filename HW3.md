# 八皇后問題
八皇后問題是指在西洋棋盤中要擺下八位皇后，但因為皇后能走的路徑為米字形(八方向)，為西洋棋中能走方向最多的棋子，因此這個問題的困難點在於擺放皇后後使這八枚棋子彼此都不會經過彼此的行進路徑。

以下是我用python寫的八皇后問題解決法
1. 檢查每列重複與否。
2. 檢查每行重複與否。
3. 檢查斜行重複與否。
4. 以上都沒有重複==輸出為解

# 程式
```py
# Made From ChatGPT
def solve_n_queens(n):
    board = [['.' for _ in range(n)] for _ in range(n)]
    solutions = []

    def is_valid(board, row, col):
        for i in range(n):
            if board[row][i] == 'Q':
                return False
            if board[i][col] == 'Q':
                return False

        i, j = row - 1, col - 1
        while i >= 0 and j >= 0:
            if board[i][j] == 'Q':
                return False
            i -= 1
            j -= 1

        i, j = row - 1, col + 1
        while i >= 0 and j < n:
            if board[i][j] == 'Q':
                return False
            i -= 1
            j += 1

        return True

    def backtrack(board, row):
        if row == n:
            solutions.append([''.join(row) for row in board])
            return

        for col in range(n):
            if is_valid(board, row, col):
                board[row][col] = 'Q'
                backtrack(board, row + 1)
                board[row][col] = '.'

    backtrack(board, 0)

    return solutions

n = 8
solutions = solve_n_queens(n)
print(f"共有 {len(solutions)} 組解:")
for i, solution in enumerate(solutions):
    print(f"解 {i+1}:")
    for row in solution:
        print(row)
    print()

```

以下是別人解決的方法
```py
def conflict(state, nextX):    
    nextY = len(state)
    return any(abs(state[i] - nextX) in (0, nextY - i) for i in range(nextY))

def queens(n, state=()):
    if len(state) == n: 
        return [()]
    ans = []
    for pos in range(n):
        if not conflict(state, pos):
            ans += [(pos,)+ result for result in queens(n, state + (pos,))]
    return ans

print(queens(8))
```

# 參考資料

[iT邦幫忙](https://ithelp.ithome.com.tw/articles/10273768)

[iT邦幫忙](https://ithelp.ithome.com.tw/articles/10220185)

[wiki](https://zh.wikipedia.org/zh-tw/%E5%85%AB%E7%9A%87%E5%90%8E%E9%97%AE%E9%A2%98)

ChatGPT 幫我生成code。

# 詢問過程

![image](https://github.com/patrick901218/ai111b/assets/79677951/0f76d1de-7b12-4be2-80ff-e1b898cfda06)

![image](https://github.com/patrick901218/ai111b/assets/79677951/5ee23771-c832-4536-8d8e-09417b7eb6df)

![image](https://github.com/patrick901218/ai111b/assets/79677951/9dadc358-d121-4122-aea4-74bdfb70ca08)

# 執行結果

> 如圖，跑了92種解

![image](https://github.com/patrick901218/ai111b/assets/79677951/ea831c8f-8882-4df0-af39-7ddfc168efa5)
