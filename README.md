# Tempo Strike

一个用手势控制的节奏游戏，类似 Beat Saber。用摄像头追踪你的双手，在 3D 空间里切割飞来的音符。

## 怎么运行

需要 Node.js。

```bash
npm install
npm run dev
```

打开浏览器访问 `http://localhost:3000`，允许摄像头权限，等模型加载完就能玩了。

## 怎么玩

1. 站在摄像头前 1.5-2 米，确保双手能完全看到
2. 红色音符用左手切，蓝色音符用右手切
3. 快速挥动手臂切割音符，速度够快才能拿到完美分数
4. 保持连击可以增加倍数（10连击2x，20连击4x，30连击8x）
5. 生命值归零就输了，击中音符会回血

## 技术栈

- React + TypeScript
- Three.js + React Three Fiber（3D 渲染）
- MediaPipe（手势追踪，本地运行，不需要 API）
- Vite（构建工具）

## 项目结构

```
components/
  GameScene.tsx  - 游戏主逻辑和 3D 场景
  Note.tsx       - 音符渲染
  Saber.tsx      - 光剑渲染
  WebcamPreview.tsx - 摄像头预览
hooks/
  useMediaPipe.ts - MediaPipe 手势追踪
constants.ts     - 游戏配置（速度、位置等）
App.tsx          - 主组件
```

## 一些细节

- 手势追踪用的是 MediaPipe，模型会从 Google 服务器下载一次，之后在本地运行，不需要联网
- 碰撞检测基于 Three.js 的 Vector3 距离计算
- 音符速度、位置、判定窗口都在 `constants.ts` 里可以调
- 当前用的音乐 BPM 是 140，可以在 `constants.ts` 里改 `SONG_URL` 和 `SONG_BPM`

## 可能遇到的问题

**摄像头打不开**
- 检查浏览器权限设置
- 确保没有其他程序占用摄像头
- 用 Chrome 或 Edge 试试

**追踪不准确**
- 光线要够亮
- 距离保持 1.5-2 米
- 手要完全在画面里

**性能卡顿**
- 关掉其他占用 GPU 的程序
- 如果显卡不行，可以在 `useMediaPipe.ts` 里把 `delegate: "GPU"` 改成 `"CPU"`

## 构建

```bash
npm run build
```

生成的文件在 `dist/` 目录。

## License

Apache-2.0
