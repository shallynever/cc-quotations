---
name: java-unit-test
description: 编写 Java 后端全链路单元测试的技能，包含完整的测试设计流程、编码规范和最佳实践
---

# Java 后端单元测试编写技能

## 触发时机
当需要为 Java 后端代码编写单元测试时，特别是 Controller 层的全链路测试。

---

## 核心流程

### 步骤零：明确测试范围

**必须先由用户告知测试范围**，包括：
- 需要测试的类（Controller / Service 等）
- 需要测试的具体方法
- 是否有特殊的测试要求或关注点

**示例交互：**
```
用户：请为 UserController 编写单元测试
用户：请为 UserService 的 save 和 update 方法编写单元测试
用户：请为 LoginController 的 login 方法编写单元测试，重点关注登录失败场景
```

**如果用户未明确范围，必须询问：**
```
请告知需要测试的范围：
1. 测试哪个类？（如：UserController、UserService）
2. 测试哪些方法？（如：全部方法 / 指定方法名）
3. 是否有特殊关注点？（如：异常场景 / 边界条件）
```

---

### 步骤一：列出全链路逻辑分支清单
- 分析接口/类的所有可识别逻辑分支
- 每个分支标注：输入条件 → 执行路径 → 预期结果
- 等待人工确认后再继续

### 步骤二：逐个给出测试用例
- 每个测试用例对应一个逻辑分支
- 使用 `methodName_condition_expectedResult` 命名格式
- 等待人工确认后再继续

### 步骤三：编写完整测试代码
- 继承 `BaseTest`
- 遵循 Given-When-Then 结构
- 编译通过即完成任务

---

## 编码规范

### 1. 配置类使用真实对象
**规则：** Controller 层全链路测试中，配置类（如 `UserManagerConfig`、`EdhSkillConfig`）使用 `@Resource` 注入真实对象，不 Mock。

**原因：** 配置类从 Spring 容器注入，Mock 会导致与实际运行环境不一致。

```java
// ✅ 正确
@Resource
private UserManagerConfig userManagerConfig;

@Resource
private EdhSkillConfig edhSkillConfig;

// ❌ 错误
@MockBean
private UserManagerConfig userManagerConfig;
```

---

### 2. 静态工具类必须 Mock
**规则：** Service 层调用的静态工具类（如 `RedisUtil`、`SecurityUtil`、`MD5Util`）必须使用 `MockedStatic` 进行 Mock。

**原因：** 静态方法无法被 Spring 管理，测试时必须显式 Mock。

```java
try (MockedStatic<RedisUtil> mockedRedisUtil = mockStatic(RedisUtil.class)) {
    mockedRedisUtil.when(() -> RedisUtil.getDataFromRedis(anyString(), anyString()))
            .thenReturn("123");

    // 测试代码...
}
```

---

### 3. Mock 参数匹配要准确
**规则：** Mock 静态方法时，如果参数包含动态值（如从配置获取），使用 `anyString()` 等匹配器。

**原因：** 配置类的真实值可能与测试假设不同，使用匹配器更健壮。

```java
// ✅ 使用匹配器处理动态配置值
mockedSecurityUtil.when(() ->
    SecurityUtil.decryptDataByAES(eq("data"), anyString(), eq("iv"))
).thenReturn("result");

// ❌ 避免硬编码配置值
mockedSecurityUtil.when(() ->
    SecurityUtil.decryptDataByAES(eq("data"), eq("hardcoded_key"), eq("iv"))
).thenReturn("result");
```

---

### 4. Mock 返回值类型必须匹配
**规则：** Mock 方法的返回值类型必须与原方法签名严格一致。

**原因：** Mockito 会检查返回类型，类型不匹配会抛出异常。

```java
// deleteData() 返回 long
mockedRedisUtil.when(() -> RedisUtil.deleteData(anyString(), anyString()))
        .thenReturn(1L);  // ✅

// storeDataToRedis() 返回 boolean
mockedRedisUtil.when(() -> RedisUtil.storeDataToRedis(anyString(), anyString(), anyString(), anyInt()))
        .thenReturn(true);  // ✅
```

---

### 5. 变量作用域要正确
**规则：** 在 try-with-resources 块内定义的变量不能在块外使用。

**原因：** response 等变量如果在 try 块内定义，验证代码也必须在 try 块内。

```java
try (MockedStatic<XXX> mocked = mockStatic(XXX.class)) {
    String response = mockMvc.perform(...)
        .andReturn().getResponse().getContentAsString();

    // ✅ 验证代码必须在 try 块内
    BaseResult<?> result = JSONObject.parseObject(response, BaseResult.class);
    assertEquals("error", result.getErrcode());
}
```

---

## 全链路测试策略

### 1. 注入真实 Service 实现
**规则：** Controller 层全链路测试应注入真实的 Service 实现，而不是 Mock Service。

**原因：** 全链路测试需要验证完整的业务逻辑流程，Mock Service 会导致 Service 内部逻辑无法执行。

```java
// ✅ 正确 - 注入真实 Service
@Autowired
private SkillService skillService;

@Autowired
private SkillMarketService skillMarketService;

// ❌ 错误 - Mock Service 会导致业务逻辑无法执行
@MockBean
private SkillService skillService;
```

---

### 2. Mock Mapper 层和外部依赖
**规则：** 全链路测试中，应 Mock Mapper 层（数据库操作）和外部依赖（RPC 调用），保持 Service 逻辑真实执行。

**Mock 层级划分：**

| 层级 | 处理方式 | 说明 |
|-----|---------|------|
| Controller | 真实注入 | 通过 MockMvc 调用 |
| Service | 真实注入 `@Autowired` | 执行真实业务逻辑 |
| Mapper | Mock `@MockBean` | 模拟数据库操作 |
| 外部 RPC | Mock `@MockBean` | 模拟远程调用 |
| 配置类 | 真实注入 `@Resource` | 从 Spring 容器获取 |

**示例：**
```java
// 注入真实的 Service
@Autowired
private SkillService skillService;

// Mock Mapper 层
@MockBean(name = "userSkillsMapperExt")
private UserSkillsMapperExt userSkillsMapperExt;

@MockBean(name = "skillInstancesMapperExt")
private SkillInstancesMapperExt skillInstancesMapperExt;

// Mock 外部依赖
@MockBean(name = "appAdapter")
private AppAdapter appAdapter;

// 配置类使用真实注入
@Resource
private EdhSkillConfig edhSkillConfig;
```

---

### 3. @MockBean 必须指定 beanName
**规则：** 使用 `@MockBean` 时必须指定 `name` 属性，确保 Mock 对象能正确替换 Spring 容器中的 Bean。

**原因：** 不指定 beanName 可能导致 Mock 对象无法正确注入，出现 Bean 冲突或找不到 Bean 的问题。

```java
// ✅ 正确 - 指定 beanName
@MockBean(name = "userSkillsMapperExt")
private UserSkillsMapperExt userSkillsMapperExt;

@MockBean(name = "skillInstancesMapperExt")
private SkillInstancesMapperExt skillInstancesMapperExt;

@MockBean(name = "userSkillsMapper")
private UserSkillsMapper userSkillsMapper;

@MockBean(name = "appAdapter")
private AppAdapter appAdapter;

// ❌ 错误 - 未指定 beanName
@MockBean
private UserSkillsMapperExt userSkillsMapperExt;
```

---

## 请求头配置规则

### 1. 根据注解类型配置请求头
**规则：** Controller 方法上的注解决定了需要添加的请求头，必须根据注解类型正确配置。

**注解与请求头对应关系：**

| 注解类型 | 需要的请求头 | 说明 |
|---------|------------|------|
| 无注解 | 无 | 不需要添加任何请求头 |
| `@UserCred` | `X-User-Cred` | Base64 编码的 UserCredDTO JSON |
| `@IDORequest` | `X-App-Id` + `X-User-Cred` | 同时需要 AppId 和 UserCred |

**示例：**
```java
// 无注解方法 - 不需要请求头
mockMvc.perform(MockMvcRequestBuilders.post("/chat/detail")
        .contentType(MediaType.APPLICATION_JSON)
        .content(JSONObject.toJSONString(req)))

// @UserCred 注解方法 - 只需要 USER_CRED
mockMvc.perform(MockMvcRequestBuilders.post("/user/list")
        .header("X-User-Cred", encodeUserCred())
        .contentType(MediaType.APPLICATION_JSON)
        .content(JSONObject.toJSONString(req)))

// @IDORequest 注解方法 - 需要 APP_ID 和 USER_CRED
mockMvc.perform(MockMvcRequestBuilders.post("/user/setStatus")
        .header("X-App-Id", TEST_APP_ID)
        .header("X-User-Cred", encodeUserCred())
        .contentType(MediaType.APPLICATION_JSON)
        .content(JSONObject.toJSONString(req)))
```

---

### 2. UserCred 编码方式
**规则：** `X-User-Cred` 请求头的值必须是 Base64 编码的 UserCredDTO JSON 字符串。

**原因：** `@UserCred` 注解的处理逻辑会 Base64 解码请求头并解析为 UserCredDTO 对象。

```java
/**
 * 编码 UserCred 为 Base64 格式的请求头值
 * 处理逻辑：Base64(JSON字符串)
 */
private String encodeUserCred() {
    UserCredDTO userCred = new UserCredDTO();
    userCred.setUserId(TEST_USER_ID);  // 设置必要的字段
    // 注意：只设置 userId，不要设置不存在的字段（如 userType）
    String json = JSONObject.toJSONString(userCred);
    return Base64.getEncoder().encodeToString(json.getBytes(StandardCharsets.UTF_8));
}
```

**测试数据示例：**
```java
private static final Long TEST_USER_ID = 531L;
private static final String TEST_APP_ID = "A888n2pctF4BRpX7km8888";
```

---

### 3. 快速判断注解类型
**判断方法：** 查看被测试的 Controller 方法上的注解，根据注解类型决定请求头配置。

| Controller | 方法 | 注解 | 请求头配置 |
|-----------|------|-----|------------|
| 无注解方法 | getSkillDetail 等 | 无 | 不添加请求头 |
| @UserCred | getEnabledSkills | @UserCred | USER_CRED |
| @UserCred | list, statistics | @UserCred | USER_CRED |
| @IDORequest | setStatus, detail | @IDORequest | APP_ID + USER_CRED |

---

## 接口与业务规则

### 1. Controller 统一返回 HTTP 200
**规则：** Controller 层统一返回 HTTP 200 状态码，通过 `BaseResult` 的 `errno` 和 `errcode` 字段区分成功/失败。

**测试示例：**
```java
// 所有测试统一使用 isOk()
.andExpect(status().isOk())

// 业务结果通过 BaseResult 判断
BaseResult<?> result = JSONObject.parseObject(response, BaseResult.class);
assertEquals("success", result.getErrcode());
```

---

### 2. 错误码使用枚举的 errCode 字段
**规则：** 测试中断言错误码时，使用 `baseResult.getErrcode()` 与枚举的 `errCode` 字段对比。

**说明：** `errCode` 是枚举名的小写形式（下划线分隔）。

```java
// UserManagerErrorCodeEnum.CALL_API_FREQUENCY_EXCEED_LIMIT
// errCode = "call_api_frequency_exceed_limit"
assertEquals("call_api_frequency_exceed_limit", baseResult.getErrcode());

// SkillErrorCodeEnum.SKILL_NOT_FOUND
// errCode = "skill_not_found"
assertEquals("skill_not_found", baseResult.getErrcode());
```

---

## 异常与稳定性

### 1. 字符编码必须指定 UTF-8
**规则：** MockMvc 测试中获取响应内容时，必须指定 UTF-8 编码，防止中文乱码。

```java
.andReturn().getResponse().getContentAsString(StandardCharsets.UTF_8);
```

---

### 2. HTTP 状态码断言统一为 200
**规则：** 所有测试统一使用 `.andExpect(status().isOk())` 验证 HTTP 状态。

**原因：** Controller 返回的都是 HTTP 200，业务错误通过 BaseResult 的错误码判断。

---

## 测试规范

### 1. Mapper 层必须完整 Mock
**规则：** 测试中涉及的所有数据库操作（Mapper 方法）都必须 Mock，包括 `selectByExample` 和 `selectByPrimaryKey`。

**原因：** 遗漏 Mapper Mock 会导致空指针或查询失败。

```java
// ✅ 完整 Mock 所有可能调用的方法
when(userInfoMapper.selectByExample(any(UserInfoQuery.class)))
        .thenReturn(Collections.singletonList(userInfo));

when(userInfoMapper.selectByPrimaryKey(123L))
        .thenReturn(userInfo);
```

---

### 2. 仅修改报错的测试方法
**规则：** 修复测试时，只修改当前报错的测试方法，不要改动其他通过的测试。

**原因：** 保持最小修改范围，避免引入新的问题。

---

### 3. Mock 对象要创建完整数据
**规则：** Mock 实体对象时，要设置所有可能被访问的字段。

```java
UserInfo userInfo = new UserInfo();
userInfo.setId(123L);
userInfo.setUsername("testUser");
userInfo.setPhone("encryptedPhone");
userInfo.setEmail("test@example.com");
// ✅ 设置所有必要字段
```

---

### 4. CaptchaService 不 Mock
**规则：** `CaptchaService` 使用真实实例，不进行 Mock。

**原因：** 验证码服务需要执行真实逻辑。

---

### 5. 测试响应结果必须验证
**规则：** 所有测试方法都必须对响应结果进行验证，不能只有请求没有断言。

**原因：** 即使是为了触发异常场景，也要验证返回的错误码是否符合预期。

```java
String response = mockMvc.perform(...)
    .andExpect(status().isOk())
    .andReturn().getResponse().getContentAsString(StandardCharsets.UTF_8);

// Then - 必须验证结果
BaseResult<?> baseResult = JSONObject.parseObject(response, BaseResult.class);
assertEquals("business_error", baseResult.getErrcode());
```

---

## Mock 使用规则

### 需要 Mock 的组件
- `xxxMapper` / `xxxMapperExt` - 数据库操作
- `RedisSyncCounter` - Redis 计数器
- `SmsAdapter` - SMS 服务适配器
- `AppAdapter` - 应用信息 RPC 调用
- 静态工具类（`RedisUtil`、`SecurityUtil`、`MD5Util` 等）

### 不需要 Mock 的组件
- Service 实现类 - 使用 `@Autowired` 注入真实对象（全链路测试）
- 配置类（`UserManagerConfig`、`EdhSkillConfig` 等）- 使用 `@Resource` 注入真实对象
- `CaptchaService` - 使用真实实例

---

## 测试代码结构模板

### Given-When-Then 结构
每个测试方法必须包含：

```java
@Test
public void methodName_condition_expectedResult() throws Exception {
    // Given - 准备测试数据和 Mock
    UserInfo userInfo = new UserInfo();
    userInfo.setId(123L);
    userInfo.setUsername("testUser");

    when(userInfoMapper.selectByPrimaryKey(123L))
            .thenReturn(userInfo);

    try (MockedStatic<RedisUtil> mockedRedisUtil = mockStatic(RedisUtil.class)) {
        mockedRedisUtil.when(() -> RedisUtil.getDataFromRedis(anyString(), anyString()))
                .thenReturn("cached_value");

        // When - 执行测试
        String response = mockMvc.perform(MockMvcRequestBuilders.post("/api/user/query")
                .header(USER_CRED_HEADER, USER_CRED_VALUE)
                .contentType(MediaType.APPLICATION_JSON)
                .content(JSONObject.toJSONString(request)))
                .andExpect(status().isOk())
                .andReturn().getResponse().getContentAsString(StandardCharsets.UTF_8);

        // Then - 验证结果
        BaseResult<?> result = JSONObject.parseObject(response, BaseResult.class);
        assertEquals("success", result.getErrcode());
    }
}
```

---

### 全链路 Controller 测试模板
```java
@SpringBootTest
@AutoConfigureMockMvc
public class XxxControllerTest extends BaseTest {

    // 注入真实的 Service
    @Autowired
    private XxxService xxxService;

    // Mock Mapper 层 - 必须指定 beanName
    @MockBean(name = "xxxMapperExt")
    private XxxMapperExt xxxMapperExt;

    @MockBean(name = "xxxMapper")
    private XxxMapper xxxMapper;

    // Mock 外部依赖
    @MockBean(name = "externalAdapter")
    private ExternalAdapter externalAdapter;

    // 配置类使用真实注入
    @Resource
    private XxxConfig xxxConfig;

    // 请求头常量
    private static final String HEADER_USER_CRED = "X-User-Cred";
    private static final String HEADER_APP_ID = "X-App-Id";

    // 测试数据
    private static final Long TEST_USER_ID = 531L;
    private static final String TEST_APP_ID = "A888n2pctF4BRpX7km8888";

    @Test
    public void queryXxx_whenConditionMet_shouldReturnSuccess() throws Exception {
        // Given - Mock Mapper 返回数据
        XxxEntity entity = new XxxEntity();
        entity.setId(1L);
        entity.setName("test");

        when(xxxMapperExt.selectByPrimaryKey(1L)).thenReturn(entity);

        // When
        String response = mockMvc.perform(MockMvcRequestBuilders.post("/xxx/query")
                .header(HEADER_APP_ID, TEST_APP_ID)
                .header(HEADER_USER_CRED, encodeUserCred())
                .contentType(MediaType.APPLICATION_JSON)
                .content(JSONObject.toJSONString(request)))
                .andExpect(status().isOk())
                .andReturn().getResponse().getContentAsString(StandardCharsets.UTF_8);

        // Then
        BaseResult<?> result = JSONObject.parseObject(response, BaseResult.class);
        assertEquals("success", result.getErrcode());
    }

    /**
     * 编码 UserCred 为 Base64 格式的请求头值
     */
    private String encodeUserCred() {
        UserCredDTO userCred = new UserCredDTO();
        userCred.setUserId(TEST_USER_ID);
        String json = JSONObject.toJSONString(userCred);
        return Base64.getEncoder().encodeToString(json.getBytes(StandardCharsets.UTF_8));
    }
}
```

---

## 测试方法命名规范

### 命名格式
`methodName_condition_expectedResult`

### 示例
```java
// 成功场景
save_whenSuccess_shouldReturnSuccess()

// 异常场景
validateSMSCode_whenCodeExpired_shouldThrowException()
queryByUserName_whenUserNotExist_shouldReturnFalse()

// 业务逻辑分支
queryByUserName_whenUserExist_shouldReturnMaskedPhone()
```

---

## 测试覆盖要求

### 1. 覆盖所有逻辑分支
每个 Controller 方法的所有逻辑分支都要有对应的测试用例。

```java
/**
 * queryByUserName 方法的逻辑分支：
 *   - 分支 1: IP 频率超限 -> CALL_API_FREQUENCY_EXCEED_LIMIT
 *   - 分支 2: 用户不存在 -> userExist=false
 *   - 分支 3: 用户存在 -> userExist=true + 脱敏手机号
 *   - 分支 4: AES 解密异常 -> SESSION_ERROR
 */
```

### 2. 每个测试方法只验证一个逻辑分支
**规则：** 一个测试方法只测试一个执行路径，不要混合多个场景。

---

## 完成标准

1. 测试类继承 `BaseTest`
2. 所有方法的全链路所有执行分支逻辑全覆盖
3. **注入真实 Service，Mock Mapper 层和外部依赖**
4. **`@MockBean` 必须指定 `name` 属性**
5. **根据方法注解正确配置请求头**
6. 测试方法命名遵循 `methodName_condition_expectedResult`
7. 包含 Given-When-Then 结构，对结果进行断言
8. Controller 相关单测使用 MockMvc 实现
9. 测试类与被测试类包名一致，存放在 test 目录下
10. 编译通过，无错误

---

## 注意事项

1. **不要过度 Mock：** 注入真实 Service，仅 Mock Mapper 层和外部依赖
2. **断言要完整：** 不仅要验证 HTTP 状态，还要验证业务返回值
3. **Mock 要完整：** 确保所有可能调用的 Mapper 方法都被 Mock
4. **编码要统一：** 响应内容统一使用 UTF-8 编码
5. **注释用中文：** 测试代码中的注释使用中文，便于理解
6. **beanName 必须指定：** `@MockBean` 必须指定 `name` 属性，避免 Bean 冲突
7. **请求头按注解配置：** 根据方法上的 `@UserCred` 或 `@IDORequest` 注解添加正确的请求头