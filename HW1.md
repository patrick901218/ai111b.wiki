# [習題 1](https://github.com/ccc111b/py2cs/tree/master/03-%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/A3-%E7%BF%92%E9%A1%8C/01-regression)

請寫一個程式可以做線性回歸

線性回歸： 給定一些 (x,y) 值，請找出最好的 a,b 值，使得

y = a+bx

與所有點的 y 軸距離總和最小。

## 參考

* [維基百科:線性迴歸](https://zh.wikipedia.org/zh-tw/%E7%B7%9A%E6%80%A7%E5%9B%9E%E6%AD%B8)

# 程式

```py
import numpy as np
import matplotlib.pyplot as plt

def linear_regression(X, Y):
    # 使用最小二乘法進行線性回歸擬合
    coefficients = np.polyfit(X, Y, 1)
    return coefficients

def plot_regression_line(X, Y, coefficients):
    # 計算回歸線上的預測值
    predicted_Y = np.polyval(coefficients, X)
    
    # 計算每個預測值和對應的 Y 值之間的差異
    differences = np.abs(predicted_Y - Y)
    
    # 計算總的距離
    total_distance = np.sum(differences)
    
    # 將回歸線的係數與新的 Y 值進行結合
    adjusted_coefficients = np.array([coefficients[0], Y[0] - coefficients[0] * X[0]])
    
    # 繪製圖形，包括調整後的回歸線
    plt.plot(X, Y, 'bo', label='Data Points')
    plt.plot(X, np.polyval(adjusted_coefficients, X), 'r-', label='Regression Line')
    plt.xlabel('X')
    plt.ylabel('Y')
    plt.legend()
    plt.show()

# 新的固定 X 和 Y 值
#new_X = np.array([1, 3, 5, 7, 9])
#new_Y = np.array([3, 6, 11, 16, 18])
new_X = np.array([2, 4, 6, 8, 10])
new_Y = np.array([6, 9, 13, 15, 20])

# 進行線性回歸
coefficients = linear_regression(new_X, new_Y)

# 繪製線性回歸線，並根據新的 Y 值進行調整
plot_regression_line(new_X, new_Y, coefficients)
```

使用chatGPT輔助生成，中間有使用過隨機生成XY，但後來發現回歸線不會隨著X軸的亂數進行移動後還是使用固定數執行。後來也有利用chatGPT解決，但還是決定上傳固定數版本。(題目為給定xy)