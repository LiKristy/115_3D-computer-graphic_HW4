# CG Assignments – Lab 4 README

## 1. 完成的項目

| 項目 | 函式 / 類別 | 狀態 |
|---|---|---|
| Barycentric Coordinates | `util::barycentric()` | ✅ |
| Phong Shading | `PhongMaterial` / `PhongVertexShader` / `PhongFragmentShader` | ✅ |
| Flat Shading | `FlatMaterial` / `FlatVertexShader` / `FlatFragmentShader` | ✅ |
| Gouraud Shading | `GouraudMaterial` / `GouraudVertexShader` / `GouraudFragmentShader` | ✅ |
| Bonus: Texture Shader | `TextureMaterial` / `TextureVertexShader` / `TextureFragmentShader` | ✅ |

## 2. 實作說明

### 2.1 Barycentric Coordinates

先把三個頂點除以 w，在 NDC 平面上解出螢幕空間的重心座標。令 `V0 = C − A`、`V1 = B − A`、`V2 = P − A`，則 `V2 = u·V0 + v·V1`。兩邊分別對 V0、V1 做內積，可得二元一次聯立方程式，解出 u、v 後：

```
λA = 1 − u − v,  λB = v,  λC = u
```

透視投影後，屬性在螢幕上不再是線性變化，因此需做 **Perspective-Correct Interpolation**：各權重除以該頂點的 w，再重新正規化使總和為 1。

```java
float alpha = lamdaA / AW.w;
float beta  = lamdaB / BW.w;
float gamma = lamdaC / CW.w;

float sum = alpha + beta + gamma;
alpha /= sum;
beta  /= sum;
gamma /= sum;
```

### 2.3 光照模型

三種著色法都使用 **Phong reflection model**，差別在於計算的位置與頻率。

```
I = Ka·Ip  +  Kd·Ip·C·max(0, N·L)  +  Ks·Ip·Cl·max(0, R·V)^m
R = normalize(2(N·L)N − L)
```

| 符號 | 意義 |
|---|---|
| Ip | 光源強度 `light.intensity` |
| Cl | 光源顏色 `light.light_color` |
| C | `light_color` 與物體顏色 `albedo` 逐分量相乘 |
| N / L / V / R | 法向量 / 指向光源 / 指向相機 / 反射方向 |

預設參數為 `Ka = (0.3, 0.3, 0.3)`、`Kd = 0.5`、`Ks = 0.5`、`m = 20`。環境光項不受物體顏色與光源顏色影響。

### 2.4 Phong Shading（逐像素）

Vertex Shader 輸出世界座標與世界法向量：

```java
gl_Position[i] = MVP.mult(aVertexPosition[i].getVector4(1.0));
w_position[i]  = M.mult(aVertexPosition[i].getVector4(1.0));
w_normal[i]    = M.mult(aVertexNormal[i].getVector4(0.0));
```

位置用 `w = 1`（受平移影響），方向用 `w = 0`（不受平移影響）。Fragment Shader 對**內插後的法向量**重新正規化，再逐像素計算光照，因此高光最平滑，但計算量最大。

### 2.5 Flat Shading（每個三角形一組資料）

Vertex Shader 取三角形第一個頂點的位置與法向量，讓三個頂點輸出相同的值：

```java
for (int i = 0; i < gl_Position.length; i++) {
    gl_Position[i] = MVP.mult(aVertexPosition[i].getVector4(1.0));
    w_position[i]  = world_pos;
    w_normal[i]    = world_face_normal;
}
```

內插相同的值結果不變，所以整個三角形的 N、L、V 一致，呈現稜角分明的面狀效果。

### 2.6 Gouraud Shading（逐頂點）

在 Vertex Shader 就算好三個頂點的顏色，因此 `GouraudMaterial` 需把 `Ka, Kd, Ks, m, albedo` 一併傳入。Fragment Shader 只回傳內插後的顏色。

```java
v_color[i] = illumination.getVector4(1.0);   // Vertex Shader
```

速度較快，但落在三角形內部的高光可能變弱或消失。

### 2.7 三種著色法比較

| 方法 | 光照計算位置 | 內插內容 | 外觀 | 成本 |
|---|---|---|---|---|
| Flat | 每像素，但輸入整面相同 | 無實質變化 | 面與面邊界明顯 | 本實作仍逐像素計算 |
| Gouraud | 每頂點 | 顏色 | 漸層平滑，高光易失真 | 低 |
| Phong | 每像素 | 位置、法向量 | 最平滑，高光準確 | 高 |
<img width="733" height="438" alt="image" src="https://github.com/user-attachments/assets/afc0399d-7865-4fac-b5c1-2e3337ca05e2" />
<img width="729" height="429" alt="image" src="https://github.com/user-attachments/assets/80e0e482-b228-4ec7-abdd-9c39038acd9b" />
<img width="742" height="421" alt="image" src="https://github.com/user-attachments/assets/ae9e6f74-a318-4daf-8c7e-6dbff0eb6e42" />


### 2.8 Bonus：Texture Shader

新增繼承 `Material` 與 Shader 的類別：

- `TextureMaterial` 建構時開啟檔案視窗選擇貼圖，並以 `loadImage()` 讀入。
- Vertex Shader 除了位置與法向量，另外輸出 UV。
- Fragment Shader 以內插後的 UV 取樣（nearest neighbor），取得的顏色取代 `albedo`，再套用 Phong 光照。

```java
int tx = int(u * (texture.width  - 1));
int ty = int((1.0 - v) * (texture.height - 1));
int c  = texture.pixels[ty * texture.width + tx];
```

UV 的 v 軸向上、影像的 y 軸向下，所以需要 `1.0 - v`。

**操作方式**：點選材質按鈕依序切換 Phong → Texture → Depth → Flat → Gouraud。選貼圖時，需將檔案類型由「Obj Files」改為「All Files」。模型必須含有 UV。
<img width="734" height="431" alt="image" src="https://github.com/user-attachments/assets/4d931de2-fb82-4985-b51d-a738671e4591" />



## 5. LLM 使用說明

Texture Shader使用LLM提供想法及完成部分程式撰寫及debug。
本 README 使用 Claude 協助撰寫。
