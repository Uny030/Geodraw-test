<!-- RDFZ lesson integration -->
# GeoDraw 接入说明

本次采用 shared 模式的静态托管：schoolData=true、bridge=false、useRuntime=false。根目录 index.html 是已提交的完整页面，免构建，仅发布入口与 css、js 目录。保留相对引用，按实际 index.html 文件 URL 打开；不发布工具、服务代码或仓库文档。不需要构建脚本、启动服务或服务端 SDK。

页面没有自有账户、登录按钮、会话接口、身份消息监听器、教师界面或受保护的学生数据操作。文字绘图、演示、旋转、导航、语音和图片输入均保持匿名可用，不增加启动登录、刷新 iframe 或身份确认后的初始化流程。宿主负责平台身份；当前没有需要读取身份的业务操作。

js/app.js 中 geodraw-upgrade-queue 是原有浏览器本地工具队列，不是学生进度或班级记录。保留读取、写入、删除、导出和页面上的本地存储说明，不宣称已同步平台。该队列不按平台学生隔离，不应存放受保护的学生信息。

未来增加受保护的数据操作时，先注册宿主身份快照监听，再读取当前课件挂载根下的 /_identity。消息须同时验证 event.source === window.parent 和 event.origin === location.origin，按身份字段去重；切换学生、班级或退出时清理旧状态并丢弃旧请求的迟到响应。仅在用户主动登录或原有受保护操作需要身份时，在当前 frameElement 派发 rdfz:lesson-identity 并停止本次操作。取消登录和身份读取失败不能影响匿名展示与导航。新增地址须兼容入口 URL 无尾斜杠的情况。

当前没有生成式模型调用。js/engine.js 使用本地规则，Kimi 仅出现在人工升级说明和导出文本中。js/inputs.js 按需从 jsDelivr 加载 Tesseract.js 5.1.0，OCR worker、核心和语言资源需要外网；语音使用浏览器 Web Speech API。保留原实现。未来接入平台模型须在有效服务端请求上下文中调用 runtimeServices.chatCompletion({messages,maxTokens,timeoutMs,signal})，读取结果的 content；流式使用 chatCompletionStream。图像使用 {type:'image',image:{data,mimeType}}。不得在静态页面导入服务端 SDK、伪造身份或复用已结束请求的授权。

本次仅进行了目录、源码和资源引用检查，未安装依赖、执行仓库脚本或运行浏览器测试。
