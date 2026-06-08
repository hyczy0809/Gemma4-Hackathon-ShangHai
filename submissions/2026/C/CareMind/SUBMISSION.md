# CareMind - 赛道 C (Edge AI) 作品提交

**队伍**: hyczy0809  
**项目名称**: CareMind  
**赛道**: C (Edge AI)  
**提交日期**: 2026-06-08

## 项目简介

CareMind 是一个痴呆症家庭护理导航应用，帮助护理者将混乱的日常护理记录转化为结构化日志、更安全的下一步行动、沟通脚本和可复制的随访摘要。

核心特点是在 **Android 设备上使用 Gemma 3 1B 模型进行端侧推理**，无需将敏感的家庭护理数据发送到云端。

## Edge AI 技术亮点

### 1. 端侧模型部署
- **模型**: Gemma 3 1B (`.litertlm` 格式，约 557MB)
- **推理引擎**: Google AI Edge LiteRT
- **硬件要求**: 普通安卓手机即可运行

### 2. 本地 AI 能力
- 护理笔记结构化提取
- 风险信号识别
- 护理建议生成
- 医疗边界保护
- 随访摘要生成

### 3. XML 结构化输出
为解决 1B 级模型的 JSON 语法稳定性问题，采用 **XML 标签输出**格式，显著提高结构化数据提取的可靠性。

### 4. 动态模型分发
- 后端扫描 Google Cloud Storage 动态生成模型目录
- APK 无需重新构建即可添加新模型
- 支持 `/api/models` 统一下载接口

## 演示说明

### 硬件演示步骤
1. 在 Android 设备上打开 CareMind
2. 进入设置 → 隐私模式
3. 显示 Gemma 3 1B 模型已加载
4. **关闭 Wi-Fi 和移动数据**
5. 输入护理笔记，如：
   ```
   外婆夜里醒了四次，一直说有人偷钱，晚饭只吃了几口，妈妈也很累。
   ```
6. CareMind 返回本地护理观察和低负担下一步行动

### 视频字幕建议
```
Network off. Gemma LiteRT runs on the Android device for local care-note understanding.
```

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Expo, React Native, Expo Router |
| 端侧模型 | Gemma 3 1B `.litertlm` |
| 原生模块 | Android Kotlin bridge |
| 后端 | FastAPI |
| 云模型 | OpenAI-compatible endpoint |
| 内存存储 | JSON-backed MVP |

## 快速启动

### 后端
```bash
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --host 127.0.0.1 --port 8090
```

### 前端 (Web)
```bash
cd frontend
npm install
EXPO_PUBLIC_CAREMIND_API_URL=http://127.0.0.1:8090 npm run web -- --port 8082
```

### Android APK
```bash
cd frontend/android
EXPO_PUBLIC_CAREMIND_API_URL=https://your-backend.com ./gradlew :app:assembleRelease
```

## 安全边界

CareMind 明确定位为**非诊断性辅助工具**：
- 不诊断痴呆症进展
- 不建议药物调整
- 不决定影像/检查需求
- 不宣称治疗或改善认知衰退

医疗相关文档处理仅限于家庭记录组织和随访沟通协助。

## 文件清单

- `README.md` - 项目完整文档
- `main.py` - FastAPI 后端服务
- `requirements.txt` - Python 依赖
- `.env.example` - 环境变量模板
- `frontend/` - React Native/Expo 前端
- `docs/PRD.md` - 产品需求文档
- `LICENSE` - MIT 许可证

## 联系方式

- GitHub: hyczy0809
- 项目仓库: https://github.com/hyczy0809/CareMind

---

*本提交遵循 Gemma 4 开发者大赛提交规范。代码包含完整的 Gemma 模型调用逻辑、端侧部署代码和结构化输出实现。*
