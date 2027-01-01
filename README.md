# CTAutoRegist 13.0.14：终端登记上报地址、完整字段与代码证据

本文分析 Android 预装组件 `com.oppo.ctautoregist`（CTAutoRegist）。它有两条不同的终端登记路径：**通过 HTTPS 向 `zzhc.vnet.cn` 上报**，以及**由符合条件的中国电信 SIM 向 `10659401` 发送二进制数据短信**。这是终端登记，不是注册网站账号。本报告不包含真实设备标识、SIM 卡数据或 APK 文件。

## 1. 样本身份

| 项目 | 结果 |
| --- | --- |
| 包名 | `com.oppo.ctautoregist` |
| 版本 | `13.0.14`，versionCode `13000014` |
| Android SDK | minSdk `33`，targetSdk `33` |
| APK SHA-256 | `8695e792daaed4374e86dbf718bd2ac521a8066b959f67405dcbebeb1f4f2f26` |
| 签名 | APK Signature Scheme v3 验证通过，证书主体包含 `O=OPPO, OU=ColorOS, CN=AndroidTeam` |
| 签名证书 SHA-256 | `64aafaf1d5bc9155a9e417a849e4f8eda1d0d1341667c28ed7c443c76f820b9a` |
| 本机对照 | 包管理器指向 `/my_bigball/priv-app/CTAutoRegist/CTAutoRegist.apk`；与被分析样本进行逐字节比对，结果一致 |

证据来自清单、签名检查和对 `classes.dex` 的 JADX 反编译。文中的 Java 名称包含混淆名和 JADX 生成的变量名。除标明“等价节选”的地方外，代码块摘自反编译结果，可用末尾的方法名复查；省略了与结论无关的日志、异常处理或分支。

## 2. 上报给哪个服务器？

**APK 内写死的联网登记地址是 `https://zzhc.vnet.cn/`。** 主机名 `zzhc.vnet.cn`，路径 `/`，没有显式端口（HTTPS 默认 443），HTTP 方法 `POST`。代码未写死该主机的 IP。本次未解析或访问该域名，不能据此确认当前后端 IP、运营主体、数据保留政策或服务是否仍在线。`10659401` 是另一条路径的短信目的号码，不是 HTTP 服务器地址。

### 2.1 从生成 JSON 到指定目的地

`v.a.k(w.a)` 的关键代码：

```java
String strA = aVar.a();
if (strA == null) {
    l.a("CTAutoRegist_RegisterThread", "register fail return jsonPair is null");
    return false;
}
JSONObject jSONObjectC = h.c("https://zzhc.vnet.cn/",
        strA.getBytes(StandardCharsets.UTF_8));
if (jSONObjectC == null) {
    l.a("CTAutoRegist_RegisterThread", "register fail return result is null");
    return false;
}
if ("0".equals(jSONObjectC.get("resultCode"))) {
    l.a("CTAutoRegist_RegisterThread",
        "register success return result = " + jSONObjectC.get("resultDesc"));
    return true;
}
```

### 2.2 实际请求体不是裸 JSON

`x.h.c(String, byte[])` 的网络调用，以及它使用的 `x.h.a(byte[])`：

```java
URLConnection uRLConnectionOpenConnection = new URL(str).openConnection();
```

```java
httpURLConnection2.setRequestMethod("POST");
httpURLConnection2.setRequestProperty("Content-Type", "application/json;charset=UTF-8");
httpURLConnection2.setDoOutput(true);
httpURLConnection2.setDoInput(true);
httpURLConnection2.setUseCaches(false);
httpURLConnection2.connect();
DataOutputStream dataOutputStream = new DataOutputStream(httpURLConnection2.getOutputStream());
dataOutputStream.writeBytes(a(bArr));
dataOutputStream.close();
```

```java
private static final String a(byte[] bArr) {
    if (bArr != null) {
        return Base64.encodeToString(bArr, 0, bArr.length, 0);
    }
    return null;
}
```

也就是说，虽然声明 `Content-Type: application/json;charset=UTF-8`，真正的请求体是 **`Base64(UTF-8(JSON))` 字符串**，不是直接写入 JSON，也不是把 Base64 再装进另一个 JSON。HTTPS 为传输提供保护；Base64 只是编码。HTTP 响应为 `200` 时，代码把响应字节按 UTF‑8 读出并解析为 JSON；登记逻辑将**字符串** `resultCode == "0"` 视为成功，`"1"`、`"2"` 和其他结果不视为成功。上报对象没有在本地先把 IMEI、IMSI 等字段脱敏。

## 3. HTTPS 上报的 30 个字段

以下是这个版本的序列化代码写入的**全部字段名**，保持原有大小写和顺序。字段值按正常路径以字符串构造；取不到值时可以是空字符串或占位值，不能把字段存在理解为每次都拿得到真实值。

| # | JSON 字段 | 内容与来源 |
| ---: | --- | --- |
| 1 | `REGVER` | 登记协议版本；`x.o.M()` 在此样本中返回 `"12.0"`，不等于 APK 版本 `13.0.14` |
| 2 | `MEID` | 设备 MEID；部分机型的分支在取不到 MEID 时用第一个 IMEI 填充 |
| 3 | `MODEL` | 机型，`Build.MODEL` 加 `OB-` 或 `RLM-` 前缀 |
| 4 | `SWVER` | 系统/固件显示构建号，`Build.DISPLAY` |
| 5 | `SIM1CDMAIMSI` | 卡槽 1 的 CDMA IMSI（订户标识，不是可拨打的手机号码） |
| 6 | `UETYPE` | 终端类型代码：代码判定支持 5G 时为 `"5"`，否则为 `"1"` |
| 7 | `SIM1ICCID` | 卡槽 1 的 ICCID（SIM 卡编号） |
| 8 | `SIM1LTEIMSI` | 卡槽 1 的 LTE IMSI |
| 9 | `SIM1TYPE` | 卡槽 1 类型：CSIM、USIM、GLOBAL 归为 `"2"`，其他已插卡类型归为 `"1"` |
| 10 | `SIM2CDMAIMSI` | 卡槽 2 的 CDMA IMSI |
| 11 | `SIM2ICCID` | 卡槽 2 的 ICCID |
| 12 | `SIM2LTEIMSI` | 卡槽 2 的 LTE IMSI |
| 13 | `SIM2TYPE` | 卡槽 2 类型，编码同 `SIM1TYPE` |
| 14 | `MACID` | 设备的出厂 Wi‑Fi MAC，调用 `getFactoryMacAddresses` 后取第一个可得结果，不是路由器地址或 Wi‑Fi 密码 |
| 15 | `OSVER` | `android` 前缀拼接 Android 版本；具体来源在系统版本属性与 `Build.VERSION.RELEASE` 之间选择 |
| 16 | `IMEI1` | 卡槽 1 对应的设备 IMEI |
| 17 | `IMEI2` | 双卡设备上卡槽 2 对应的设备 IMEI |
| 18 | `DATASIM` | 数据卡槽；默认数据订阅槽索引为 0 时写 `"1"`，否则写 `"2"` |
| 19 | `SIM1VoLTESW` | 卡槽 1 VoLTE 状态：`"1"` 开启，`"2"` 关闭、无卡或读取出错，`"3"` 平台不支持 |
| 20 | `SIM2VoLTESW` | 卡槽 2 VoLTE 状态，编码同 `SIM1VoLTESW` |
| 21 | `ROM` | 系统与数据分区容量换算出的设备存储规格，不是文件内容 |
| 22 | `RAM` | 物理 RAM 容量规格；代码读取 `/proc/meminfo` 的 `MemTotal` 后换算，不是内存内容 |
| 23 | `SIM1CELLID` | 卡槽 1 的基站小区标识；代码包含 GSM CID、CDMA 基站 ID，以及 LTE/NR 小区 ID 获取路径 |
| 24 | `SIM2CELLID` | 卡槽 2 的基站小区标识；不是 GPS 经纬度 |
| 25 | `5GSW1` | 卡槽 1 的 5G 开关状态：`"1"` 开、`"0"` 关、`"2"` 不支持（含部分非双 5G 情况）、`"3"` 不显示开关、`"FF"` 无卡 |
| 26 | `5GSW2` | 卡槽 2 的 5G 开关状态，编码同 `5GSW1`；不支持双卡时可为空 |
| 27 | `ACCESSTYPE` | 接入方式，代码检测到可用 Wi‑Fi 时写 `"2"`，否则写 `"1"` |
| 28 | `REGDATE` | 手机本地生成的登记时间，格式 `yyyy-MM-dd HH:mm:ss`，字段本身没有时区偏移 |
| 29 | `NWTYPE1` | 卡槽 1 的网络制式归类码 `"2"` / `"3"` / `"4"` / `"5"`；取不到或条件不满足时可写 `"0"` 或 `"FF"` |
| 30 | `NWTYPE2` | 卡槽 2 的网络制式归类码，编码同 `NWTYPE1` |

### 3.1 完整的 JSON 写入语句

`w.a.a()`，只保留真正上报的 `jSONObject` 的写入语句，顺序未改；原有的空值检查、异常处理和供日志使用的 `jSONObject2` 不在此块中。

```java
jSONObject.put("REGVER", this.f189c);
jSONObject.put("MEID", this.f190d);
jSONObject.put("MODEL", this.f191e);
jSONObject.put("SWVER", this.f192f);
jSONObject.put("SIM1CDMAIMSI", this.f193g);
jSONObject.put("UETYPE", this.f194h);
jSONObject.put("SIM1ICCID", this.f195i);
jSONObject.put("SIM1LTEIMSI", this.f196j);
jSONObject.put("SIM1TYPE", this.f197k);
jSONObject.put("SIM2CDMAIMSI", this.f198l);
jSONObject.put("SIM2ICCID", this.f188b);
jSONObject.put("SIM2LTEIMSI", this.f199m);
jSONObject.put("SIM2TYPE", this.f200n);
jSONObject.put("MACID", this.f201o);
jSONObject.put("OSVER", this.f202p);
jSONObject.put("IMEI1", this.f203q);
jSONObject.put("IMEI2", this.f204r);
jSONObject.put("DATASIM", this.f205s);
jSONObject.put("SIM1VoLTESW", this.f206t);
jSONObject.put("SIM2VoLTESW", this.f207u);
jSONObject.put("ROM", this.f209w);
jSONObject.put("RAM", this.f210x);
jSONObject.put("SIM1CELLID", this.f211y);
jSONObject.put("SIM2CELLID", this.f212z);
jSONObject.put("5GSW1", this.A);
jSONObject.put("5GSW2", this.B);
jSONObject.put("ACCESSTYPE", this.C);
jSONObject.put("REGDATE", this.D);
jSONObject.put("NWTYPE1", this.E);
jSONObject.put("NWTYPE2", this.F);
```

**日志脱敏不等于传输脱敏。** 同一个方法为日志单独构造了另一个对象。以下语句展示了两者的区别（非连续摘录）：

```java
jSONObject.put("IMEI1", this.f203q);         // 原字段值，进入上报对象
jSONObject2.put("IMEI1", l.e(this.f203q));   // 处理后进入日志对象
// ...
this.f208v = jSONObject.toString();
// ...
l.d(str, "device info : " + jSONObject2.toString());
return this.f208v;
```

### 3.2 双卡字段怎样被取出？

`w.b.a(Context, a)` 在同一个设备对象里填两个卡槽的字段。以下为同一方法的非连续摘录，`0`、`1` 是两个卡槽索引：

```java
aVar.f193g = o.R(this.f213a, 0);  // SIM1CDMAIMSI
aVar.f195i = o.T(0);              // SIM1ICCID
aVar.f196j = o.V(this.f213a, 0);  // SIM1LTEIMSI
aVar.f198l = o.R(this.f213a, 1);  // SIM2CDMAIMSI
aVar.f188b = o.T(1);              // SIM2ICCID
aVar.f199m = o.V(this.f213a, 1);  // SIM2LTEIMSI
aVar.f201o = o.y();               // MACID
aVar.f203q = o.t();               // IMEI1
aVar.f204r = o.u(this.f213a);     // IMEI2
aVar.f211y = o.j(0);              // SIM1CELLID
aVar.f212z = o.j(1);              // SIM2CELLID
```

因此，即使登记由其中一张卡触发，**HTTPS 请求也可以带上两张卡的标识**。读取不到或没有第二张卡时，可能写入空字符串或 `FF` 等值；ICCID 的某些全零占位值在序列化时会转换为空字符串。

## 4. 另一条路径：向 `10659401` 发 IMS 数据短信

`ImsSmsSim1RegisterService.g(byte[])` 的发送调用（格式化换行）：

```java
SmsManager.getSmsManagerForSubscriptionId(this.f51h).sendDataMessage(
    "10659401", null, (short) 0, bArr,
    PendingIntent.getBroadcast(this.f54k, 0,
        new Intent(this.f54k, (Class<?>) e.class), 201326592),
    null);
```

`ImsSmsSim2RegisterService.g(byte[])` 也用对应卡槽的订阅 ID 发往同一个号码：

```java
SmsManager smsManagerForSubscriptionId = SmsManager.getSmsManagerForSubscriptionId(this.f68h);
if (o.x0(this.f71k, 1).booleanValue()) {
    smsManagerForSubscriptionId.sendDataMessage(
        "10659401", null, (short) 0, bArr, broadcast, null);
}
```

`sendDataMessage` 中的 `(short) 0` 是**短信数据目的端口**，不是 HTTPS 端口。常规入口会检查开机引导已完成、发送卡为电信卡、卡槽已插卡，以及 IMS 状态和是否需要重新登记；发送时再次检查该卡及其中国网络驻留状态。代码监听 `android.intent.action.RECEIVE_SMS_REG_ACK`，用回执里的 `phone` 匹配卡槽，用 `result` 判断结果。收到成功回执后保存该卡的 LTE IMSI；失败路径安排约 10 分钟级重试，另有约 30 天的周期计划。

### 4.1 短信载荷字段与字节结构

`x.j.a(Context, int)` 返回两个字符串：第一个用原始值构建，第二个用于日志，IMEI 和 IMSI 经过遮盖。这里 `strS` 是**发送卡所在槽**对应的 IMEI，`strS2` 是另一槽的 IMEI 或占位值；`str` 是**发送卡的 LTE IMSI**。下列格式是代码中的类 XML 标签，不是标准 XML 结构。

```java
String strA = o.A();                  // 机型
// strS、strS2 根据发送卡槽取两个 IMEI，缺值时处理为空或占位值
String strC = i2 == 0 ? c(context, 0) : c(context, 1);
String str = strC != null ? strC : ""; // 发送卡的 LTE IMSI
String str2 = Build.DISPLAY;          // 固件显示构建号
String strO = o.O(context, i2);       // 卡槽/运营商与数据卡状态组合
return new String[] {
    String.format("<a><b>%s<c>%s<d>%s<e>%s<f>%s<g>%s</a>",
        strA, strS, strS2, str, str2, strO),
    String.format("<a><b>%s<c>%s<d>%s<e>%s<f>%s<g>%s</a>",
        strA, l.e(strS), l.e(strS2), l.e(str), str2, strO)
};
```

| 标签 | 值 |
| --- | --- |
| `<b>` | 带前缀的设备机型 |
| `<c>` | 发送槽的 IMEI |
| `<d>` | 另一槽的 IMEI；依设备和读取结果可为占位值或空 |
| `<e>` | 发送卡的 LTE IMSI |
| `<f>` | `Build.DISPLAY` 固件构建号 |
| `<g>` | 两个数字拼接：若发送卡是默认数据卡，第一位看另一槽，否则看发送槽。运营商分类按 `x.o` 枚举顺序编码：`0` 无对应卡/单卡、`1` 移动、`2` 联通、`3` 电信、`4` 其他、`5` 广电。第二位为 `1`（默认值或发送卡是默认数据卡）或 `2`（双卡判断中发送卡不是默认数据卡） |

`x.j.b(Context, int)` 还在第一个字符串前加四字节头。以下节选中的 `4` 是**此短信格式的协议版本**，与 HTTPS 的 `REGVER` 不是一回事：

```java
byte length = (byte) strArrA[0].length();
int i3 = length + 4;
// ...
byte[] bArr = new byte[i3];
int i4 = 4;
bArr[0] = 4;
bArr[1] = 3;
bArr[2] = length;
bArr[3] = 0;
for (byte b2 : strArrA[0].getBytes(StandardCharsets.UTF_8)) {
    bArr[i4] = b2;
    i4++;
}
return bArr;
```

所以在这个短信载荷里能看到 IMEI 和 LTE IMSI；**没有在这个构造器里看到 ICCID、Wi‑Fi MAC 或基站小区 ID**。注意长度字节按 Java `String.length()` 填写，后续正文才转 UTF‑8，不能简单把它描述成“按 UTF‑8 字节数计算的长度”。

## 5. 什么时候才会发？

1. `RegisterReceiver` 处理开机、设备激活、厂商插卡事件、主卡切换、VoLTE / 5G 状态变化等。开机等路径通常安排约 **2 分钟后**检查；常规入口检查设备是否完成开机向导。
2. 联网线程先确认有可用 SIM、需要登记、并且满足 SIM/驻留和联网条件。未登记、ICCID 变化、特定主卡和开关状态变化或周期任务，都可能触发重新登记。**有一条 Wi‑Fi 分支只要求有已插入且驻留中国网络的 SIM，不要求那张 SIM 已识别为电信卡。** 不走该 Wi‑Fi 分支时还会检查电信卡和移动数据条件。
3. 成功后记录 ICCID、登记状态和周期起始时间，清掉相关开关变化标记；失败时有约 **30 秒**、**5 分钟**、**1 小时**的相应重试安排，成功后有约 **30 天**的周期任务。这些是代码设置的定时值，不是观测到的上报频率。

## 6. 源码证据索引与分析边界

| 证据 | 反编译定位 |
| --- | --- |
| 固定 HTTPS 地址、`resultCode` 检查 | `v.a#k(w.a)`（JADX `v/a.java`，约 207–237 行） |
| HTTP 方法、请求头、Base64、响应读取 | `x.h#a(byte[])` 与 `x.h#c(String, byte[])`（`x/h.java`，约 24–29、53–91 行） |
| 全部 HTTPS 字段及日志对象 | `w.a#a()`（`w/a.java`，约 95–250 行） |
| 字段数据来源 | `w.b#a(Context, w.a)`（`w/b.java`，约 19–63 行）；辅助方法在 `x.o`、`x.p`、`x.q` |
| 短信目的号码、回执、发送限制 | `com.oppo.ctautoregist.ImsSmsSim1RegisterService`（约 100–119、152–191 行）、`ImsSmsSim2RegisterService`（约 101–119、156–196 行） |
| 短信格式和字段 | `x.j#a(Context, int)` 与 `x.j#b(Context, int)`（`x/j.java`，约 9–60 行）；`<g>` 的组装在 `x.o#O(Context, int)` |
| 触发、去重、周期 | `RegisterReceiver#onReceive`、`v.a#run()` 与 `#d()`/`#f()`/`#h()`、`x.a`、`w.c#e()`；有反编译控制流警告的分支辅以 JADX fallback 输出复核 |

**确认的是 APK 中存在什么发送逻辑，不是这台手机实际发送过什么。** 分析未运行或安装样本、未发起网络请求、未发送短信、未抓包。未在已定位的上报代码中发现普通短信正文、验证码、通讯录内容、手机号或 GPS 经纬度作为载荷。基站小区 ID 则确实列在 HTTPS 字段中，可关联大致区域。APK 的权限声明也不等于相应权限均已获准或功能均已执行。发布时建议只上传本文，不上传原始 APK、包含真实标识的视频或日志、以及带真实标识的请求样本。
