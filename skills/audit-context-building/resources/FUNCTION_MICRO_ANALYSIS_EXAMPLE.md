# 函数微观分析示例

本示例演示了遵循逐函数微结构检查清单的完整微观分析。

---

## 目标：`upload_handler.py` 中的 `handle_file_upload(request) -> JsonResponse`

**目的：**
处理用户通过 HTTP POST 上传文件的请求。这是 Web 应用的核心文件处理操作，它：
- 验证用户认证状态和上传权限
- 校验文件类型、大小和内容
- 生成安全的存储路径防止路径穿越
- 将文件写入服务器存储并在数据库中创建记录
- 返回文件的访问 URL

这是一个关键的安全边界操作，直接处理不受信任的用户输入（文件名、文件内容、Content-Type），影响服务器文件系统完整性和其他用户的安全。

---

**输入与假设：**

*参数：*
- `request`（HttpRequest）：Django HTTP 请求对象。包含用户上传的文件和元数据。完全不受信任的输入。

*隐式输入：*
- `request.user`：当前认证用户对象。来自会话中间件，假设认证中间件已正确执行。
- `request.FILES['file']`：上传的文件对象（InMemoryUploadedFile 或 TemporaryUploadedFile）。
- `settings.UPLOAD_DIR`：配置的上传目录路径。假设已在部署时正确配置且目录存在。
- `settings.MAX_UPLOAD_SIZE`：最大允许上传大小（字节）。从环境变量读取。
- `settings.ALLOWED_EXTENSIONS`：允许的文件扩展名白名单。硬编码在配置中。

*前置条件：*
- 用户已通过认证（`@login_required` 装饰器保证）
- 请求方法为 POST 且 Content-Type 为 multipart/form-data
- `request.FILES` 中存在 'file' 键
- 上传目录 `settings.UPLOAD_DIR` 存在且应用进程有写权限

*信任假设：*
- Django 的认证中间件正确验证了 session token
- Django 的文件上传处理器正确解析了 multipart 数据（大文件写入临时文件而非全部加载到内存）
- 操作系统文件权限正确配置，上传目录与其他用户数据隔离
- 数据库连接可靠，事务能保证一致性
- `uuid4()` 产生足够随机的文件名，不可被预测

---

**输出与副作用：**

*返回值：*
- 成功：`JsonResponse({"url": file_url, "id": file_id}, status=201)`
- 失败：`JsonResponse({"error": error_message}, status=4xx)`

*状态写入：*
- 文件系统：在 `UPLOAD_DIR/<user_id>/<uuid>.<ext>` 写入文件
- 数据库：在 `uploaded_files` 表插入记录（id、user_id、filename、path、size、content_type、created_at）

*外部交互：*
- 文件系统写入：`open(filepath, 'wb')` + 分块写入
- 数据库 INSERT：通过 ORM 创建 `UploadedFile` 模型实例
- 可选：调用 `clamav_client.scan(filepath)` 进行病毒扫描（如配置启用）

*日志记录：*
- `logger.info(f"File uploaded: {file_id} by user {user_id}")`

*后置条件：*
- 文件已安全写入磁盘且大小 <= MAX_UPLOAD_SIZE
- 数据库记录与磁盘文件一致（路径指向实际存在的文件）
- 返回的 URL 可通过后续 GET 请求访问该文件
- 文件名已被替换为 UUID，原始文件名仅存储在数据库中

---

**逐代码块分析：**

```python
# L15-17: 认证与权限检查
@login_required
@require_POST
def handle_file_upload(request):
```
- **做什么：** 通过装饰器强制要求用户已认证且请求方法为 POST
- **为什么在这里：** 从代码阅读角度看，这是函数的第一道防线
- **假设：** `@login_required` 正确验证 session，未认证用户被重定向到登录页
- **依赖：** Django 认证中间件已在请求管道中执行，`request.user` 已被正确填充

#### ⚠ 验证前可达性分析（Pre-Validation Reachability Analysis）

**核心问题：** `@login_required` 看起来是"第一行代码"，但它真的是攻击者触达的第一个执行点吗？

**答案是否定的。** 在 Django 请求生命周期中，大量代码在视图装饰器执行之前已经运行完毕。必须反向追踪请求管道，找出认证检查之前攻击者已经能触发的所有代码路径：

**Django 请求管道执行顺序（认证检查之前）：**

```
攻击者 HTTP 请求
  │
  ├─ 1. WSGI/ASGI 服务器接收原始 TCP 数据 → 解析 HTTP 头
  │     └─ 可达性：✅ 完全预认证
  │     └─ 攻击面：畸形 HTTP 头、超长 Header、HTTP 走私
  │
  ├─ 2. SecurityMiddleware.process_request()
  │     └─ 可达性：✅ 完全预认证
  │     └─ 行为：HTTPS 重定向、HSTS 头
  │
  ├─ 3. SessionMiddleware.process_request()
  │     └─ 可达性：✅ 完全预认证
  │     └─ 行为：从 Cookie 读取 session_id，查询 session 后端（数据库/Redis）
  │     └─ 攻击面：伪造/超长 session_id 触发数据库查询或缓存查询
  │
  ├─ 4. CommonMiddleware.process_request()
  │     └─ 可达性：✅ 完全预认证
  │     └─ 行为：URL 标准化、APPEND_SLASH 重定向
  │
  ├─ 5. CsrfViewMiddleware.process_request()
  │     └─ 可达性：✅ 完全预认证
  │     └─ 行为：读取 CSRF cookie（但验证延迟到 process_view）
  │
  ├─ 6. AuthenticationMiddleware.process_request()
  │     └─ 可达性：✅ 完全预认证
  │     └─ 行为：从 session 加载用户对象 → 数据库查询
  │     └─ 攻击面：精心构造的 session 数据触发反序列化
  │
  ├─ 7. URL 路由解析 (URLResolver)
  │     └─ 可达性：✅ 完全预认证
  │     └─ 行为：正则/路径匹配找到视图函数
  │     └─ 攻击面：ReDoS（如果 URL patterns 使用了有回溯的正则）
  │
  ├─ 8. ★ MultiPartParser 触发点 ★
  │     └─ 可达性：✅ 完全预认证
  │     └─ 触发条件：Django 在首次访问 request.POST 或 request.FILES 时
  │     │   惰性解析 multipart body。但 CsrfViewMiddleware.process_view()
  │     │   在视图执行之前会访问 request.POST 来读取 csrfmiddlewaretoken，
  │     │   从而触发完整的 multipart 解析。
  │     └─ 关键行为：
  │     │   - 读取整个请求体（受 DATA_UPLOAD_MAX_MEMORY_SIZE 限制，默认 2.5MB）
  │     │   - 超过阈值的文件写入 /tmp（TemporaryUploadedFile）
  │     │   - 文件名从 Content-Disposition 头提取 → 传入文件系统临时路径
  │     └─ 攻击面：
  │         ├─ 预认证 DoS：发送大量 multipart 请求，每个刚好低于
  │         │   DATA_UPLOAD_MAX_MEMORY_SIZE 但足够消耗内存/tmp空间
  │         ├─ 预认证 /tmp 耗尽：大文件直接写入临时目录，
  │         │   在 @login_required 拒绝请求之前文件已经落盘
  │         ├─ 畸形 multipart boundary：触发解析器异常或无限循环
  │         └─ Content-Disposition 文件名注入：虽然 Django 的
  │            TemporaryUploadedFile 使用随机名，但自定义上传处理器可能不会
  │
  ├─ 9. CsrfViewMiddleware.process_view() → CSRF token 验证
  │     └─ 可达性：✅ 完全预认证（但 POST 请求在此被 CSRF 拦截）
  │     └─ 注意：如果视图标记了 @csrf_exempt，此检查被跳过
  │
  └─ 10. ★ @login_required 装饰器执行 ★ ← 你的代码以为的"第一行"
        └─ 到此为止，以上所有代码已对未认证攻击者完全可达
```

**预认证攻击面总结：**

| 攻击向量 | 触发点 | 影响 |
|----------|--------|------|
| multipart 解析导致 /tmp 写入 | CsrfViewMiddleware.process_view() 访问 request.POST | 预认证磁盘耗尽 DoS |
| 大量并发请求消耗内存 | MultiPartParser 将小文件加载到内存 | 预认证内存耗尽 DoS |
| 超长/畸形 session_id | SessionMiddleware | 预认证数据库/缓存查询放大 |
| ReDoS URL 模式 | URLResolver | 预认证 CPU 耗尽 |
| HTTP 请求走私 | WSGI 服务器 | 绕过所有中间件检查 |

**关键不变量（需要验证）：**
- `DATA_UPLOAD_MAX_MEMORY_SIZE` 和 `FILE_UPLOAD_MAX_MEMORY_SIZE` 是否配置了合理值？
- 反向代理（Nginx/ALB）是否在应用层之前限制了 `client_max_body_size`？
- `/tmp` 分区是否有容量限制或独立挂载？
- 是否有速率限制（rate limiting）在认证之前拦截暴力请求？

**审计方法论要点：**
当你看到一个函数以认证/授权检查开头时，永远要问：
1. **这个检查真的是请求到达的第一个执行点吗？** → 追踪框架管道
2. **在这个检查之前，攻击者的输入已经被哪些代码处理过了？** → 中间件、解析器、路由
3. **这些预认证处理是否有资源消耗或副作用？** → 内存、磁盘、数据库、CPU
4. **框架是否提供了在更早阶段拦截的机制？** → 反向代理层限制、自定义中间件
5. **即使请求最终被拒绝，预认证阶段的副作用是否被清理了？** → 临时文件、缓存条目

- **第一性原理：** 认证检查的代码位置 ≠ 认证检查的执行时机。框架的请求管道在你的代码之前执行，攻击者的输入在认证之前就已被解析和处理。必须将分析范围扩展到框架层。
- **5 个为什么：**
  - 为什么 `@login_required` 不能阻止预认证攻击？→ 它只是一个视图装饰器，在中间件之后执行
  - 为什么中间件在装饰器之前？→ Django 请求管道设计：中间件 → URL 路由 → 视图
  - 为什么 multipart 在认证前解析？→ CSRF 中间件需要读取 POST body 来验证 token
  - 为什么这构成安全风险？→ 未认证用户可以触发磁盘写入和内存分配
  - 为什么开发者容易忽略这一点？→ 装饰器在代码中是"第一行"，造成了安全边界的错觉

---

```python
# L19-22: 文件存在性验证
uploaded_file = request.FILES.get('file')
if not uploaded_file:
    return JsonResponse({"error": "No file provided"}, status=400)
```
- **做什么：** 从请求中提取上传文件对象，验证文件确实存在
- **为什么在这里：** 在任何文件操作之前，确认有文件可处理
- **假设：** Django 已正确解析 multipart 请求体；如果请求不是 multipart，`request.FILES` 为空字典
- **依赖：** 请求中间件已处理 Content-Type 和 body 解析
- **建立的不变量：** `uploaded_file is not None`（后续代码可安全访问文件属性）

---

```python
# L25-28: 文件大小验证
if uploaded_file.size > settings.MAX_UPLOAD_SIZE:
    return JsonResponse(
        {"error": f"File too large. Max: {settings.MAX_UPLOAD_SIZE} bytes"},
        status=413
    )
```
- **做什么：** 检查文件大小是否超过配置的上限
- **为什么在这里：** 在读取文件内容之前；大小检查是低成本操作
- **假设：** `uploaded_file.size` 准确反映实际文件大小；Django 在解析 multipart 时已计算此值
- **建立的不变量：** `uploaded_file.size <= MAX_UPLOAD_SIZE`
- **第一性原理：** 资源限制必须在消耗资源之前执行，防止拒绝服务
- **5 个为什么：**
  - 为什么要限制大小？→ 防止磁盘空间耗尽和内存溢出
  - 为什么不在 Nginx 层限制？→ 应该两层都限制（纵深防御），但应用层需要友好的错误消息
  - 为什么在扩展名检查之前？→ 大小检查更快（O(1) 属性读取 vs 字符串解析）
  - 为什么用配置值而非硬编码？→ 不同部署环境可能有不同的存储限制
  - 为什么信任 uploaded_file.size？→ Django 从 Content-Length 和实际读取字节数取较小值

---

```python
# L31-36: 文件扩展名验证
original_filename = uploaded_file.name
ext = os.path.splitext(original_filename)[1].lower()
if ext not in settings.ALLOWED_EXTENSIONS:
    return JsonResponse(
        {"error": f"File type not allowed: {ext}"},
        status=415
    )
```
- **做什么：** 提取原始文件名的扩展名，与白名单对比
- **为什么在这里：** 在写入文件之前，确保文件类型在允许范围内
- **假设：** 扩展名白名单足够限制危险文件类型；`.lower()` 处理了大小写绕过
- **建立的不变量：** `ext in ALLOWED_EXTENSIONS`
- **风险考量：**
  - 攻击者可以伪造扩展名（evil.php.jpg → 取决于 splitext 行为）
  - 双扩展名问题：`file.php.png` 在某些 web 服务器上可能被当作 PHP 执行
  - 仅靠扩展名判断不可靠 → 需要结合 Content-Type 和 magic bytes 验证
  - `uploaded_file.name` 来自客户端 HTTP 请求，完全不受信任
- **5 个怎么做：**
  - 怎么判断文件类型？→ 从文件名提取扩展名
  - 怎么防止大小写绕过？→ `.lower()` 标准化
  - 怎么确定白名单？→ 从 settings.ALLOWED_EXTENSIONS 读取
  - 怎么处理无扩展名文件？→ `splitext` 返回空字符串，不在白名单中，被拒绝
  - 怎么增强可靠性？→ 应结合 magic bytes 检测（此处未实现 — 注意点）

---

```python
# L39-43: 内容类型二次验证
detected_type = magic.from_buffer(uploaded_file.read(2048), mime=True)
uploaded_file.seek(0)  # 重置文件指针
if detected_type not in settings.ALLOWED_MIME_TYPES:
    return JsonResponse(
        {"error": "File content does not match allowed types"}, status=415
    )
```
- **做什么：** 读取文件头 2048 字节，用 libmagic 检测实际 MIME 类型，与白名单对比
- **为什么在这里：** 扩展名验证之后；纵深防御，防止扩展名伪造
- **假设：** `python-magic` 正确封装了 libmagic；2048 字节足够识别大多数文件类型
- **依赖：** 前面的扩展名检查已通过；`uploaded_file` 文件指针在起始位置
- **建立的不变量：** 文件的实际内容类型与声明的扩展名一致
- **第一性原理：** 永远不要信任客户端声明的类型；基于实际内容判断
- **5 个为什么：**
  - 为什么不信任扩展名？→ 客户端可以随意设置文件名
  - 为什么不信任 Content-Type 头？→ 同样来自客户端，可以伪造
  - 为什么读 2048 字节？→ magic bytes 通常在文件开头，2048 字节覆盖大多数签名
  - 为什么要 seek(0)？→ 后续写入需要从头开始读取完整文件
  - 为什么用白名单而非黑名单？→ 白名单更安全；黑名单容易遗漏新的危险类型

---

```python
# L46-49: 安全路径生成
file_id = uuid4().hex
safe_filename = f"{file_id}{ext}"
user_dir = os.path.join(settings.UPLOAD_DIR, str(request.user.id))
filepath = os.path.join(user_dir, safe_filename)
```
- **做什么：** 生成基于 UUID 的安全文件名和按用户隔离的存储路径
- **为什么在这里：** 在验证全部通过之后、实际写入之前；准备安全的存储位置
- **假设：** `uuid4()` 产生密码学安全的随机值，文件名不可预测和碰撞
- **建立的不变量：** `safe_filename` 不包含路径分隔符或特殊字符；`filepath` 始终在 `UPLOAD_DIR` 下
- **风险考量：**
  - 路径穿越：`ext` 来自用户输入，如果 `ext = '/../../../etc/cron.d/evil'`？ → `os.path.splitext` 只取最后一个 `.` 后的部分，但仍需验证 ext 不包含 `/` 或 `\`
  - 符号链接攻击：如果 `user_dir` 是符号链接指向敏感目录？ → 应使用 `os.path.realpath` 验证
  - `request.user.id` 用于路径：假设为整数/UUID，但如果是可注入字符串？ → Django 用户 ID 为自增整数，安全
- **5 个为什么：**
  - 为什么不用原始文件名？→ 防止路径穿越（`../../etc/passwd`）和文件名冲突
  - 为什么用 UUID？→ 不可预测（防枚举）、不碰撞（防覆盖）
  - 为什么按用户分目录？→ 隔离 + 便于权限管理和配额控制
  - 为什么保留原始扩展名？→ 正确的 Content-Type 响应头依赖扩展名
  - 为什么用 os.path.join？→ 跨平台路径拼接，避免手动拼接引入的错误

---

```python
# L52-54: 创建用户目录
os.makedirs(user_dir, mode=0o750, exist_ok=True)
```
- **做什么：** 确保用户的上传目录存在，不存在则创建
- **为什么在这里：** 在文件写入之前；目录必须存在
- **假设：** 应用进程对 UPLOAD_DIR 有写权限；`exist_ok=True` 处理并发创建的竞态
- **依赖：** `user_dir` 已由上一步安全生成
- **建立的不变量：** `user_dir` 目录存在且权限为 750（所有者读写执行，组读执行，其他无权限）
- **风险考量：**
  - `mode=0o750`：如果 umask 更宽松，实际权限可能比预期更开放
  - 竞态条件：`exist_ok=True` 处理了 TOCTOU，但如果同时有人删除目录？ → 极端情况，write 时会报错

---

```python
# L57-62: 文件写入
with open(filepath, 'wb') as dest:
    for chunk in uploaded_file.chunks(chunk_size=8192):
        dest.write(chunk)
```
- **做什么：** 分块将上传文件写入磁盘
- **为什么在这里：** 所有验证通过后；实际的持久化操作
- **假设：** `uploaded_file.chunks()` 正确地逐块读取文件内容；磁盘有足够空间
- **依赖：** `filepath` 安全生成；`user_dir` 已存在；`uploaded_file.seek(0)` 已在 magic 检测后重置
- **建立的不变量：** 文件已完整写入磁盘，大小与 `uploaded_file.size` 一致
- **第一性原理：** 分块写入避免将大文件一次性加载到内存，防止内存耗尽
- **风险考量：**
  - 磁盘满：`dest.write()` 可能抛出 `OSError` → 需要异常处理清理已写入的部分文件
  - 写入过程中断电/崩溃：产生不完整文件 → 应考虑先写临时文件再原子 rename
  - 文件内容与 magic 检测时可能不同（TOCTOU）？ → 不适用，因为是同一个 uploaded_file 对象
- **5 个怎么做：**
  - 怎么避免内存溢出？→ 分块写入，每次 8192 字节
  - 怎么确保原子性？→ 此处未做（注意点）；理想方案是写临时文件后 rename
  - 怎么处理写入失败？→ `with` 语句确保文件句柄关闭，但未清理部分写入
  - 怎么设置文件权限？→ 继承 umask（此处未显式设置 — 注意点）
  - 怎么防止并发写入同一文件？→ UUID 文件名使碰撞概率可忽略

---

```python
# L65-73: 数据库记录创建
try:
    file_record = UploadedFile.objects.create(
        id=file_id,
        user=request.user,
        original_filename=original_filename,
        storage_path=filepath,
        size=uploaded_file.size,
        content_type=detected_type,
    )
except IntegrityError:
    os.remove(filepath)
    return JsonResponse({"error": "Upload failed"}, status=500)
```
- **做什么：** 在数据库中创建上传文件的元数据记录；失败时清理已写入的文件
- **为什么在这里：** 在文件成功写入磁盘之后；保证文件和记录的一致性
- **假设：** ORM 正确处理 SQL 参数化（防注入）；`IntegrityError` 捕获主键冲突
- **依赖：** `filepath` 处的文件已成功写入；`file_id` 全局唯一
- **建立的不变量：** 数据库记录与磁盘文件一一对应
- **风险考量：**
  - `original_filename` 存入数据库：如果包含特殊字符（如 `'; DROP TABLE --`）？ → ORM 参数化查询保护
  - 如果 DB 写入成功但文件被删？→ 产生悬挂引用（需定期清理任务）
  - 如果 DB 写入失败但 `os.remove` 也失败？→ 磁盘上残留孤立文件
  - `original_filename` 后续显示给用户时需要 HTML 转义（XSS 风险在渲染层）
- **5 个为什么：**
  - 为什么先写文件后写数据库？→ 文件写入更容易失败（磁盘满），先执行高风险操作
  - 为什么不用事务包裹？→ 文件系统操作不在数据库事务范围内，需要手动补偿
  - 为什么存原始文件名？→ 用户下载时需要恢复原始文件名
  - 为什么捕获 IntegrityError？→ UUID 碰撞概率极低但非零，防御性编程
  - 为什么失败时返回 500 而非具体错误？→ 不向客户端暴露内部错误详情

---

```python
# L76-79: 构建响应 URL 并返回
file_url = f"/api/files/{file_id}/download"
logger.info(f"File uploaded: {file_id} by user {request.user.id}, size={uploaded_file.size}")
return JsonResponse({"url": file_url, "id": file_id}, status=201)
```
- **做什么：** 构建文件的下载 URL，记录日志，返回成功响应
- **为什么在这里：** 所有操作成功完成后；最后一步
- **假设：** `/api/files/{id}/download` 路由存在且有独立的权限校验
- **建立的不变量：** 返回的 URL 可通过后续 GET 请求访问该文件
- **风险考量：**
  - URL 中的 `file_id` 是否可枚举？→ UUID 不可枚举，但下载端点仍需验证用户权限
  - 日志中包含 user_id 和文件大小：满足审计需求但不包含敏感信息（如文件名可能包含敏感信息）
  - 返回 `file_id` 给客户端：如果后续 API 仅凭 ID 授权下载而不验证用户？→ IDOR 风险
- **第一性原理：** 响应只应包含客户端需要的最小信息
- **5 个怎么做：**
  - 怎么让用户能下载？→ 返回带 ID 的 URL
  - 怎么确保只有上传者能下载？→ 下载端点需独立做权限校验（不在此函数范围内）
  - 怎么记录审计轨迹？→ 结构化日志，包含 who/what/when
  - 怎么处理日志注入？→ 如果 user_id 是整数则安全；f-string 不引入额外风险
  - 怎么应对 URL 泄露？→ UUID 不可猜测 + 下载端点应验证权限（纵深防御）

---

**跨函数依赖：**

*内部调用：*
- `UploadedFile.objects.create(...)`：Django ORM 模型方法，执行 INSERT SQL
  - 依赖：数据库连接可用；`uploaded_files` 表存在
  - 返回：新创建的 `UploadedFile` 实例
- `uploaded_file.chunks(chunk_size=8192)`：Django 文件上传对象方法
  - 依赖：文件内容仍可读取（文件指针已重置）
  - 返回：文件内容的字节块迭代器

*外部调用（出站）：*
- `magic.from_buffer(data, mime=True)`：python-magic 库调用 libmagic
  - 假设：libmagic 已安装且 magic 数据库可用
  - 风险：如果文件头经过精心构造，magic 可能误判（如 polyglot 文件）
  - 失败：抛出异常 → 当前未捕获，会导致 500 错误
- `os.makedirs()`、`open()`、`os.remove()`：操作系统文件系统调用
  - 假设：文件系统正常；应用进程有对应权限
  - 风险：竞态条件（TOCTOU）；权限不足；磁盘满
  - 失败：抛出 `OSError` → 部分情况未处理

*被谁调用：*
- URL 路由：`POST /api/files/upload` → `handle_file_upload`
- 前端：通过 `FormData` + `fetch()` 或 `<form>` 提交
- 可能被 API 客户端直接调用

*共享状态：*
- `uploaded_files` 数据库表：与 `download_handler()`、`delete_handler()`、`list_files()` 共享
- 文件系统 `UPLOAD_DIR`：与 `download_handler()`（读取）和 `cleanup_task()`（删除过期文件）共享
- 用户配额（如有实现）：与配额检查中间件共享

*不变量耦合：*
- **文件-记录一致性：** 每个磁盘文件必须有对应的数据库记录，反之亦然
  - `handle_file_upload` 创建两者；`delete_handler` 必须同时删除两者
  - 如果一方失败需要补偿（当前仅处理了 DB 失败时删除文件）
- **用户隔离：** 文件存储在 `UPLOAD_DIR/<user_id>/` 下，下载时必须验证请求者 == 文件所有者
  - upload 写入时通过目录结构隔离
  - download 读取时必须通过数据库查询验证 `file.user_id == request.user.id`
- **大小限制：** `MAX_UPLOAD_SIZE` 在此函数和反向代理（Nginx `client_max_body_size`）两层强制
  - 两者应配置一致，否则可能出现 Nginx 允许但应用拒绝（体验差）或应用允许但 Nginx 拒绝（413 无友好提示）

*传播给调用者的假设：*
- 调用者（前端/API 客户端）必须在请求中包含有效的 session cookie 或认证令牌
- 调用者必须使用 `multipart/form-data` 编码并将文件放在 `file` 字段
- 调用者应处理各种 HTTP 状态码：201（成功）、400（无文件）、413（过大）、415（类型不允许）、500（服务器错误）
- 调用者获得的 `file_id` 和 `url` 仅对当前用户有效（下载端点会验证权限）
