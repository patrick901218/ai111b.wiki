# 旅行推銷員問題(TSP)

我一開始以為這是和演算法課程中自找的專案裡的"七橋問題"相同，但查閱相關資料後才發現他們倆只是相似而非完全一樣。TSP問題更加關注最短路徑的計算，而七橋問題則關注是否存在符合特定條件的路徑。

# 程式
```py
# 使用chatGPT產生

import numpy as np

def tsp_nearest_neighbor(distances, start_city):
    num_cities = len(distances)
    path = [start_city]  # 存儲遍歷順序的路徑
    unvisited_cities = list(range(num_cities))
    unvisited_cities.remove(start_city)

    current_city = start_city
    while unvisited_cities:
        nearest_city = min(unvisited_cities, key=lambda city: distances[current_city][city])
        path.append(nearest_city)
        unvisited_cities.remove(nearest_city)
        current_city = nearest_city

    path.append(start_city)  # 返回起點

    return path

# 建立一個距離矩陣作為示例
distances = np.array([[0, 2, 9, 10],
                     [1, 0, 6, 4],
                     [15, 7, 0, 8],
                     [6, 3, 12, 0]])

start_city = 0  # 起始城市的索引
path = tsp_nearest_neighbor(distances, start_city)
print("最佳路徑:", path)

```

## 使用swap的程式
```py
#生產自chatgpt
import numpy as np

def tsp_swap(distances, start_city):
    num_cities = len(distances)
    current_path = list(range(num_cities))  # 初始路徑為順序遍歷
    best_path = current_path.copy()  # 最佳路徑的副本
    best_distance = calculate_distance(distances, best_path)

    improvement = True
    while improvement:
        improvement = False
        for i in range(1, num_cities - 1):
            for j in range(i + 1, num_cities):
                new_path = current_path.copy()
                new_path[i], new_path[j] = new_path[j], new_path[i]  # 交換城市位置
                new_distance = calculate_distance(distances, new_path)
                if new_distance < best_distance:
                    best_path = new_path.copy()
                    best_distance = new_distance
                    improvement = True
        current_path = best_path.copy()

    return best_path

def calculate_distance(distances, path):
    num_cities = len(path)
    distance = 0
    for i in range(num_cities - 1):
        city1, city2 = path[i], path[i + 1]
        distance += distances[city1][city2]
    distance += distances[path[-1]][path[0]]  # 回到起點的距離

    return distance

# 建立一個距離矩陣作為示例
distances = np.array([[0, 2, 9, 10],
                     [1, 0, 6, 4],
                     [15, 7, 0, 8],
                     [6, 3, 12, 0]])

start_city = 0  # 起始城市的索引
path = tsp_swap(distances, start_city)
print("最佳路徑:", path)
```
# 執行結果

![image](https://github.com/patrick901218/ai111b/assets/79677951/8ed0d4f6-c4d1-4a1a-9114-a4cf001ba234)

![image](https://github.com/patrick901218/ai111b/assets/79677951/2a615ab5-2398-4955-8f87-b3e71d9ff4b9)

# 詢問過程

![image](https://github.com/patrick901218/ai111b/assets/79677951/8067c4fa-f018-480e-aaa3-5cca5ab10d4a)

![image](https://github.com/patrick901218/ai111b/assets/79677951/230bd2cc-42a6-472d-a190-99a53cdfd131)

![image](https://github.com/patrick901218/ai111b/assets/79677951/0223b83d-a858-414b-9528-0338fa1afdb0)

![image](https://github.com/patrick901218/ai111b/assets/79677951/beeff8c0-775a-4fb5-a43a-5326c37d35b1)

# 心得
在做作業前有聽老師講解過，大概知道要怎麼做後使用chatGPT生成，但在將老師的程式碼執行後其實看不太懂，看了其他人交的作業後也不太能理解，直到自己生成程式碼後查看以及反覆詢問chatGPT才能理解。