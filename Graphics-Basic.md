# Clip Space

![image](https://github.com/user-attachments/assets/f1d4f890-de22-4125-a686-72307667c799)
(cf: [LearnWebGPU](https://eliemichel.github.io/LearnWebGPU/basic-3d-rendering/3d-meshes/projection-matrices.html))

[Vulkan has the Y direction reversed](https://www.kdab.com/projection-matrices-with-vulkan-part-1/), but Lumino flips Y with the VK_KHR_MAINTENANCE1 extension.



# Face Front (winding order)

- `CW` (clock-wise)

<details>
<summary>Reason</summary>
主流のゲームエンジンに合わせたためです。

- Unity(CW): https://docs.unity3d.com/ja/2022.1/Manual/AnatomyofaMesh.html
- Godot(CW): https://docs.godotengine.org/ja/4.x/classes/class_arraymesh.html
- Babylon.js(CW): https://doc.babylonjs.com/typedoc/enums/BABYLON.Orientation
- UE(CW): https://orenda.co.jp/blog/ue4-%E7%B0%A1%E5%8D%98%E3%81%AA%E3%83%97%E3%83%AD%E3%82%B7%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%AB%E3%83%A1%E3%83%83%E3%82%B7%E3%83%A5%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%A6%E3%81%BF/
- pixi.js(CW):

WebGPU などのグラフィックス API ではデフォルトが CCW である点とは異なるため注意が必要です。

</details>
