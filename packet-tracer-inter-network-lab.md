# Connecting Two Networks with a Router in Cisco Packet Tracer
# ربط شبكتين عبر راوتر في Cisco Packet Tracer

---

## 1. Goal / الهدف

**EN:** Build two separate LAN segments connected through a router, configure IP addressing and default gateways, and verify end-to-end communication with `ping`.

**AR:** بناء شبكتين محليتين منفصلتين مربوطتين عبر راوتر، وضبط عناوين IP والبوابات الافتراضية، والتحقق من الاتصال من طرف إلى طرف باستخدام `ping`.

---

## 2. Topology / الطوبولوجيا

```
PC0 ─┐                              ┌─ PC4
PC1 ─┼─ Switch0 ─ Router1 ─ Switch1 ┼─ PC3
PC2 ─┘                              └─ PC5
```

| Network | Subnet | Devices | Gateway |
|---|---|---|---|
| LAN 1 | 192.168.1.0/24 | PC0, PC1, PC2 via Switch0 | 192.168.1.4 |
| LAN 2 | 192.168.10.0/24 | PC3, PC4, PC5 via Switch1 | 192.168.10.4 |

Note: `x.x.x.0` is the network address and is never assigned to a device.
ملاحظة: `x.x.x.0` هو عنوان الشبكة ولا يُعطى لأي جهاز.

---

## 3. Addressing Table / جدول العناوين

| Device / الجهاز | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.4 |
| PC1 | 192.168.1.3 | 255.255.255.0 | 192.168.1.4 |
| PC2 | 192.168.1.5 | 255.255.255.0 | 192.168.1.4 |
| PC3 | 192.168.10.2 | 255.255.255.0 | 192.168.10.4 |
| PC4 | 192.168.10.1 | 255.255.255.0 | 192.168.10.4 |
| PC5 | 192.168.10.3 | 255.255.255.0 | 192.168.10.4 |
| Router1 Gi0/0/0 | 192.168.1.4 | 255.255.255.0 | — |
| Router1 Gi0/0/1 | 192.168.10.4 | 255.255.255.0 | — |

---

## 4. Router Configuration (CLI) / إعداد الراوتر

**EN:** Open Router1 → CLI tab, then enter the following commands.
**AR:** افتح Router1 ← تبويب CLI، ثم أدخل الأوامر التالية.

```
Router> enable
Router# configure terminal
Router(config)# interface GigabitEthernet0/0/0
Router(config-if)# ip address 192.168.1.4 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface GigabitEthernet0/0/1
Router(config-if)# ip address 192.168.10.4 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# end
Router# show ip interface brief
```

**EN:** `no shutdown` enables the interface, since router interfaces are administratively down by default. `show ip interface brief` should show both interfaces as `up/up`.
**AR:** الأمر `no shutdown` يفعّل الواجهة، لأنها تكون مغلقة افتراضياً. ويجب أن يُظهر `show ip interface brief` الواجهتين بحالة `up/up`.

---

## 5. Host Configuration / إعداد الأجهزة

**EN:** For each PC: Desktop → IP Configuration → select **Static** and enter the values from the table in section 3.
**AR:** لكل جهاز: Desktop ← IP Configuration ← اختر **Static** وأدخل القيم من الجدول في القسم 3.

---

## 6. Verification / التحقق

**EN:** Test in this order to isolate any failure:
**AR:** اختبر بهذا الترتيب لتحديد مكان الخلل إن وجد:

1. `ping 192.168.1.4` from PC0 — tests the first hop (local gateway).
2. `ping 192.168.10.4` from PC0 — tests the router's second interface.
3. `ping 192.168.10.1` from PC0 — tests end-to-end communication.

**Expected result / النتيجة المتوقعة:**
- Pings to the same LAN succeed without the router.
- Pings to LAN 2 succeed through the router, and the reply TTL is lower by one than on a local reply (a visible sign that a router forwarded the packet).

---

## 7. Troubleshooting Lessons / دروس من الأخطاء

| Problem / المشكلة | Cause / السبب | Fix / الحل |
|---|---|---|
| Duplicate replies when pinging `192.168.10.0` | Pinging the network address, not a host | Ping a host address such as `192.168.10.1` |
| Ping to other LAN fails | Gateway set to wrong network or left empty | Set the gateway to the router interface on the host's own LAN |
| First ping request times out, then works | ARP resolution on first contact | Normal behavior; ping again for a clean result |
| Router interface down | Missing `no shutdown` | Enter `no shutdown` on each interface |

---

## 8. What I Learned / ما تعلمته

**EN:**
- **Switch** forwards frames inside one network using MAC addresses.
- **Router** connects different networks and forwards packets based on the destination IP.
- **Default Gateway** is where a host sends any traffic destined for another network.
- **Destination IP stays the same** from source to destination, while **destination MAC changes at each hop**.
- **ARP** resolves an IP address to a MAC address on the local network.
- Comparing the destination IP with the subnet mask tells a host whether the target is local or remote.

**AR:**
- **السويتش** ينقل الإطارات داخل الشبكة الواحدة باستخدام عناوين MAC.
- **الراوتر** يربط الشبكات المختلفة وينقل الحزم بناءً على عنوان IP الوجهة.
- **البوابة الافتراضية (Default Gateway)** هي المكان الذي يرسل إليه الجهاز كل ما يتجه إلى شبكة أخرى.
- **عنوان IP الوجهة يبقى ثابتاً** من المصدر إلى الوجهة، بينما **عنوان MAC الوجهة يتغير عند كل قفزة**.
- **ARP** يحوّل عنوان IP إلى عنوان MAC داخل الشبكة المحلية.
- مقارنة IP الوجهة مع قناع الشبكة تخبر الجهاز هل الهدف محلي أم بعيد.

---

## 9. Next Steps / الخطوات القادمة

**EN:** Add a second router, introduce a static route or a routing protocol, then compare the routing tables.
**AR:** إضافة راوتر ثانٍ، وتجربة Static Route أو بروتوكول توجيه، ثم مقارنة جداول التوجيه.

---

## 10. Privacy Note / ملاحظة الخصوصية

**EN:** This lab uses private, isolated addresses only. Do not publish your real network's IP addresses, public IP, or building network details.
**AR:** هذا التمرين يستخدم عناوين خاصة ومعزولة فقط. لا تنشر عناوين شبكتك الحقيقية أو عنوان IP العام أو تفاصيل شبكة المبنى.
