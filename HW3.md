# 八皇后問題
八皇后問題是指在西洋棋盤中要擺下八位皇后，但因為皇后能走的路徑為米字形(八方向)，為西洋棋中能走方向最多的棋子，因此這個問題的困難點在於擺放皇后後使這八枚棋子彼此都不會經過彼此的行進路徑。

以下是我用python寫的八皇后問題解決法
1. 檢查每列重複與否。
2. 檢查每行重複與否。
3. 檢查斜行重複與否。
4. 以上都沒有重複==輸出為解

# 程式
```py
def is_safe(board, row, col):
    # 檢查同一列是否有皇后
    for i in range(row):
        if board[i] == col:
            return False
    
    # 檢查左上至右下的對角線是否有皇后
    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i] == j:
            return False
    
    # 檢查右上至左下的對角線是否有皇后
    for i, j in zip(range(row, -1, -1), range(col, 8, 1)):
        if board[i] == j:
            return False
    
    return True


def solve_n_queens():
    board = [-1] * 8  # 初始化棋盤，-1表示空格
    solutions = []  # 存儲所有解
    
    def backtrack(row):
        if row == 8:  # 找到一個解
            solutions.append(board.copy())
        else:
            for col in range(8):
                if is_safe(board, row, col):
                    board[row] = col  # 放置皇后
                    backtrack(row + 1)  # 遞歸處理下一行
                    board[row] = -1  # 回溯，移除皇后
    
    backtrack(0)  # 從第一行開始回溯
    return solutions


# 執行八皇后問題的解決方案
solutions = solve_n_queens()

# 輸出解決方案
for solution in solutions:
    for row in range(8):
        col = solution[row]
        position = f"{row+1}{chr(col+65)}"
        print(position, end=" ")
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

ChatGPT 幫我生成棋盤位置和提供基礎code。