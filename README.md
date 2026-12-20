# 居里溫度與磁性微觀模擬

[中文說明](#中文說明)｜[English](#english)

## 中文說明

互動式網頁教材，用原子磁矩與磁疇的變化，呈現鐵磁性材料在居里溫度上下的磁性行為。

## 線上使用

**[開啟模擬器](https://xun73.github.io/curie-temperature-magnetism-simulator/)**

不需安裝，使用現代瀏覽器即可操作。頁面會依瀏覽器語言自動顯示中文或英文，也可使用右上角按鈕切換。

## 操作方式

1. **加熱**：將材料加熱至居里溫度以上，觀察熱擾動使原子磁矩失去有序排列。
2. **2A 降溫（無外部磁場）**：觀察鄰近磁矩形成小型磁疇，但不同磁疇方向互相抵消。
3. **2B 降溫（有外部磁場 B）**：調整磁場強度與方向，觀察磁疇沿外場方向排列及淨磁化增加。
4. **回復初始狀態**：回到低溫且強磁化的初始狀態。

## 功能特色

- 以 450 個箭頭呈現原子磁矩
- 高於居里溫度時的隨機熱擾動
- 低於居里溫度時的細小、不規則磁疇
- 可調整外部磁場強度及上下左右方向
- 外部條形磁鐵與 N／S 極視覺提示
- 即時計算並顯示淨磁化百分比
- 響應式桌面與行動裝置版面
- 中文／英文介面及瀏覽器語言偵測
- 支援 `prefers-reduced-motion`

## 模型說明

本模擬是用於概念教學的簡化模型：

- 每支箭頭代表一個原子磁矩。
- 高於居里溫度 `T_c` 時，使用完全無序且擾動的磁矩表示順磁狀態。
- 低於 `T_c` 時，以相鄰約 3×3 個磁矩組成一個小型磁疇。
- 無外場時，磁疇方向近似互相抵消；有外場時，部分磁疇會傾向外場方向。
- 真實磁疇的形狀、尺度與演化會受晶體結構、缺陷、應力、磁疇壁能量及磁滯等因素影響，並非固定的方形區塊。

因此，本工具適合用來理解居里溫度、磁疇與宏觀磁化之間的關係，不適合作為定量材料模擬。

## 本機使用

下載 `index.html` 後以瀏覽器開啟即可。頁面樣式使用 Tailwind CSS CDN 與 Google Fonts，完整顯示需要網路連線。

## 技術

- HTML、CSS、原生 JavaScript
- Tailwind CSS CDN
- 無需建置流程或後端服務

---

## English

# Curie Temperature and Microscopic Magnetism Simulation

An interactive educational webpage that illustrates how atomic magnetic moments and magnetic domains change when a ferromagnetic material crosses its Curie temperature.

## Live Demo

**[Open the simulation](https://xun73.github.io/curie-temperature-magnetism-simulator/)**

No installation is required. The interface automatically selects Chinese or English based on the browser language, and the language can also be changed using the button in the upper-right corner.

## How to Use

1. **Heat Up:** Raise the material above its Curie temperature and observe thermal agitation disrupting the ordered magnetic moments.
2. **2A — Cool Down Without an External Field:** Observe neighboring moments form small magnetic domains whose different orientations largely cancel one another.
3. **2B — Cool Down With an External Field B:** Adjust the field strength and direction, then observe more domains favor the field direction and increase the net magnetization.
4. **Reset:** Return to the initial low-temperature, strongly magnetized state.

## Features

- 450 arrows representing atomic magnetic moments
- Random thermal fluctuations above the Curie temperature
- Small, irregular magnetic domains below the Curie temperature
- Adjustable external-field strength and four field directions
- External bar-magnet visualization with N and S poles
- Real-time net-magnetization percentage
- Responsive layout for desktop and mobile devices
- Chinese and English interfaces with browser-language detection
- Support for `prefers-reduced-motion`

## Model Description and Limitations

This simulation is a simplified conceptual model for teaching:

- Each arrow represents an atomic magnetic moment.
- Above the Curie temperature `T_c`, disordered and fluctuating moments represent the paramagnetic state.
- Below `T_c`, groups of approximately 3×3 neighboring moments represent small magnetic domains.
- Without an external field, differently oriented domains approximately cancel one another. With an external field, some domains favor the field direction.
- Real magnetic domains do not form fixed square blocks. Their shapes, sizes, and evolution depend on crystal structure, defects, stress, domain-wall energy, hysteresis, and other factors.

The tool is intended to explain the conceptual relationship among Curie temperature, magnetic domains, and macroscopic magnetization. It is not a quantitative material simulation.

## Local Use

Download `index.html` and open it in a modern browser. Tailwind CSS and Google Fonts are loaded from CDNs, so an internet connection is required for the complete styling.

## Technology

- HTML, CSS, and vanilla JavaScript
- Tailwind CSS CDN
- No build process or backend required
