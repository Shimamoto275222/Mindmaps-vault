---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
IP/packet ^JM7kr5bN

IP/packet ^A0i3JMXy

TCP/UDP - Port ^7HVWNohZ

Why need ports? ^7HyRNM79

Client side: 1 máy chạy nhiều ứng dụng
-> Port là cổng để phân biệt đầu nhận
dữ liệu của các ứng dụng ^jqh4nchE

Port: 16 bit 0-> 65535 ^ZTz1wf8l

Socket = IP:port
Mỗi kết nối được xác định bằng 5-tuple
(giao thức, Src IP, Src port, Dst IP, Dst port) ^WoNBr0qc

TCP ^WFc99Ji3

1. Connection-oriented — phải bắt tay trước ^4qcNhf5c

2. Reliable — không mất byte nào ^cuOaOjA9

3. Ordered — đúng thứ tự ^g9B6z84R

4. Flow control — không "dìm chết" receiver ^1MipaSqD

Client ^FPDBUUqr

Server ^nm1TTuh0

CLOSED ^X6QYpr6K

LISTEN ^GRg8pZXb

← trạng thái ban đầu → ^NQQBKR7Y

SYN_SENT ^caSMk7Ts

1. SYN, seq=1000 ^UG9NcZnl

Bước 1: client chứng minh
mình gửi được ^n3A7mxUY

SYN_RECEIVED ^Nztk0cOC

2. SYN+ACK, seq=5000, ack=1001 ^sJyh9Mpy

Bước 2: server chứng minh mình
nhận được + gửi được ^nTAw6p9r

ESTABLISHED ^E8wx3D3s

3. ACK, ack=5001 ^5AJMMOPK

Bước 3: client chứng minh
mình nhận được ^Z7tPT2HC

ESTABLISHED ^DbYGwqgA

Bắt đầu gửi data (cả 2 chiều) ^t7ksmSqT

Process Client ^rz4AsU1S

Kernel Client ^U2niZJ6C

Kernel Server ^Zo0yA0lY

Process Server ^6EDYNtw2

Ô xanh = trạng thái TCP, thuộc về từng socket trong kernel.
Process không có trạng thái TCP — chỉ giữ fd trỏ tới socket. ^15R7549L

socket() → bind(:80) → listen() ^UKVRDLPN

LISTEN ^ifHbjf49

tạo SYN Queue + Accept Queue ^rMRolmfE

SYN Queue: đang bắt tay dở (SYN_RECV)
Accept Queue: đã bắt tay xong,
chờ process gọi accept() ^bwkVgeQH

accept() ^vNkQwse0

ngủ (block)
chờ Accept Queue có hàng ^ims0D0Pa

accept() chỉ ngủ khi socket là blocking
và Accept Queue đang rỗng ^Cn54Qfqt

socket() → connect(IP:80) ^wo9gig8n

ngủ (block) ^dK8lZsKE

chọn ephemeral port (Src port) ^35KMAZea

SYN_SENT ^1K1U8cXy

Process chỉ gọi syscall rồi ngủ chờ —
cả 3 bước ①②③ do 2 kernel tự làm ^jmKt2rKp

① SYN, seq=x ^0uHEo1Ik

tạo bản ghi tạm → cho vào SYN Queue ^5GAsfeCe

SYN_RECV ^MUBAzaXZ

② SYN+ACK, seq=y, ack=x+1 ^aoHGts7E

ESTABLISHED ^BnOtXd1s

Client ESTABLISHED trước server
(ngay khi nhận ②). Nếu ③ bị mất →
gói data đầu tiên (mang cờ ACK)
vẫn hoàn tất bắt tay. ^z9NdT7l1

③ ACK, ack=y+1 ^PhPtQyD4

đánh thức → connect() OK ^G5cRojzM

write() gửi data ^kL8qIgKX

tạo Connected Socket
SYN Queue → Accept Queue ^XdVoaD2L

ESTABLISHED ^u26TlM1R

Connected Socket tạo ngay khi nhận ③,
nằm sẵn trong Accept Queue.
accept() chỉ lấy ra + cấp fd mới —
chưa accept() vẫn ESTABLISHED. ^Ixup2K99

Xem trên Linux: ss -lnt → dòng LISTEN
Recv-Q = số kết nối đang chờ accept()
Send-Q = sức chứa Accept Queue ^2nMKQG43

đánh thức → accept() trả fd mới ^wxaNuPSr

đọc/ghi qua fd mới ^CibyFN2K

Listening Socket vẫn LISTEN ở :80 (đón client tiếp).
Connected Socket dùng chung port 80 →
kernel phân biệt bằng 5-tuple,
server không đổi sang port khác. ^E6seVsgD

Client ^oEk4d9eJ

Server ^3XZzWLAg

ESTABLISHED ^tZ8ueA11

ESTABLISHED ^TPxxHSD0

← đang truyền data → ^olPGtccE

FIN_WAIT_1 ^qGkBIjSD

Ví dụ client đóng trước (active close).
Bên nào đóng trước cũng được. ^I3ElNIhv

1. FIN, seq=2000 ^PqKmeNwI

Bước 1: client hết data để gửi
→ đóng chiều Client → Server ^dLkIzCO0

CLOSE_WAIT ^t6rUrGsK

2. ACK, ack=2001 ^yxkt6GXA

Bước 2: server xác nhận FIN. Chiều
Server → Client vẫn mở: server vẫn
gửi tiếp data được (half-close) ^mpaPdVRy

FIN_WAIT_2 ^HQVB19r2

Vì sao đóng cần 4 bước? Bước 2 và 3 tách nhau
vì server có thể còn data. Không còn gì thì
server gộp 2 + 3 thành 1 gói FIN+ACK. ^p8z3XRRU

data còn lại (nếu có) ^QqHs4TfM

LAST_ACK ^UqEncVOE

server cũng gọi close() ^DF2UXLtK

3. FIN, seq=7000 ^qzt3x9yu

Bước 3: server hết data
→ đóng chiều Server → Client ^M0OuRJXi

TIME_WAIT ^Wo1HKIxv

4. ACK, ack=7001 ^GUTZJlZ5

Bước 4: client xác nhận FIN của server ^yRYIR5FU

CLOSED ^s13x0sI9

chờ 2×MSL (60s) ^u1AFj5hS

Chỉ bên đóng trước mới có TIME_WAIT.
Chờ 2×MSL (Linux: 60s) để:
• gửi lại ACK bước 4 nếu nó bị mất
• gói cũ lạc đường không lẫn vào
  kết nối mới cùng 5-tuple ^99aNLHnP

CLOSED ^4jZRJDPw

Process Client ^CQGUya7w

Kernel Client ^KATgwo5q

Kernel Server ^3fJ4jdlG

Process Server ^RCOj64a4

ESTABLISHED ^4XeDwpQS

ESTABLISHED ^PPhn0iXy

ngủ trong read()
chờ data ^OvQKzJKS

close(fd) ^nQjbtwma

close() trả về ngay
→ làm việc khác / exit ^oNOAV5sC

Process không chờ ①–④:
phần đóng do kernel tự làm ^epBqAhlD

gửi nốt data trong send buffer
→ gửi FIN ^jlY5IPfT

FIN_WAIT_1 ^Z1OMS8kL

① FIN, seq=u ^uHpa7Y6f

đánh dấu EOF (client hết data)
→ gửi ACK ^9khO0Pu0

CLOSE_WAIT ^SXF64jFQ

② ACK, ack=u+1 ^aN8sw7xd

đánh thức → read() trả 0 ^TlkQkC1A

FIN_WAIT_2 ^E5vIf43P

Chờ FIN của server. Socket đã close()
thì kernel chỉ chờ tối đa
tcp_fin_timeout (mặc định 60s) ^Lbmkrg80

read() = 0 → biết client đã đóng
xử lý nốt, vẫn write() được ^qkMI41Hy

Server ở CLOSE_WAIT tới khi process
gọi close(). Quên close() → socket kẹt
CLOSE_WAIT mãi (lỗi leak fd hay gặp) ^RnIMHjCZ

close(fd) ^u7jCG7fg

gửi FIN ^reNEdF8n

LAST_ACK ^0efg5Yl0

③ FIN, seq=w ^OE1tir1F

TIME_WAIT ^FtzLvX1o

④ ACK, ack=w+1 ^RtFyM5dp

giải phóng socket ^BmSWxTgP

CLOSED ^0qRgcwHF

giữ socket 2×MSL (60s) ^Zj2JZc8u

Socket TIME_WAIT không còn
process nào giữ — ss -tanp
thấy cột Process trống.
Hết 60s kernel tự giải phóng. ^aFH1jURw

CLOSED ^jJmT6rok

Bắt tay 3 bước (3-way handshake) ^mmHgxoDt

Bắt tay 3 bước — góc nhìn Kernel / Process (Linux) ^wAerWWyV

Đóng kết nối 4 bước (4-way close) ^DTqgo2pf

Đóng 4 bước — góc nhìn Kernel / Process (Linux) ^7MGCwJgv

Chú thích: ^cC8yFrKP

Hành động ^Rzzcbs69

Trạng thái TCP ^mG0CWU5d

Giải thích ^DsAkKI3u

Chú thích: ^XbrYyM89

Hành động ^ANtcpYCn

Trạng thái TCP ^eq8Yti2K

Giải thích ^4aGMZpxi

Server side: 1 server kết nối nhiều client
-> Mọi client vào cùng 1 port (vd 443)
-> Server phân biệt client bằng
IP + Src port của client (5-tuple) ^ptgUzEjf

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.28.1",
	"elements": [
		{
			"type": "rectangle",
			"version": 286,
			"versionNonce": 1560393989,
			"isDeleted": false,
			"id": "FhJxNdKD5B6NvaR-2Z8c1",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -734.659090909091,
			"y": -143.89217654896237,
			"strokeColor": "#0000",
			"backgroundColor": "#0000",
			"width": 69.318181818182,
			"height": 87.40118577075118,
			"seed": 957615339,
			"groupIds": [
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [
				{
					"id": "9exhc0WQ",
					"type": "arrow"
				},
				{
					"id": "nmqpAxk2",
					"type": "arrow"
				}
			],
			"updated": 1795273201644,
			"index": "b00",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 524,
			"versionNonce": 1183433323,
			"isDeleted": false,
			"id": "FF-Dgp-12FBhu4Ztpf9fm",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -731.358793137186,
			"y": -89.08870791460464,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 64.08785503715862,
			"height": 52.469588919311136,
			"seed": 276379531,
			"groupIds": [
				"0hBGJMZ0I2VeH40xqVwNA",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.1873913889975719,
					13.304788618825329
				],
				[
					32.60610168557199,
					32.98088446356697
				],
				[
					62.96350670317353,
					14.991311119803237
				],
				[
					64.08785503715862,
					0
				],
				[
					31.48175335158672,
					-19.488704455744163
				],
				[
					0,
					0
				]
			],
			"index": "b01",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 374,
			"versionNonce": 547110155,
			"isDeleted": false,
			"id": "RkOaqSZcv-tlqZ5pghTVt",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -698.9400828406083,
			"y": -57.419563174018606,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 7.882455739614875e-14,
			"height": 12.742614451832685,
			"seed": 589303339,
			"groupIds": [
				"0hBGJMZ0I2VeH40xqVwNA",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					7.882455739614875e-14,
					-12.742614451832685
				]
			],
			"index": "b02",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 390,
			"versionNonce": 331768747,
			"isDeleted": false,
			"id": "8UulX-dZKUCnXt9BjMvYQ",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -730.9840103591894,
			"y": -88.71392513660959,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 62.77611531417578,
			"height": 18.364356121758817,
			"seed": 1945309387,
			"groupIds": [
				"0hBGJMZ0I2VeH40xqVwNA",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					32.04392751857936,
					18.364356121758817
				],
				[
					62.77611531417578,
					0.9369569449877022
				]
			],
			"index": "b03",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 323,
			"versionNonce": 2016589387,
			"isDeleted": false,
			"id": "yZN-A5gWVenIC3ZqXMN_J",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -696.1292120056464,
			"y": -63.97826178893291,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 15.061702818419864,
			"height": 8.432612504889256,
			"seed": 1150074731,
			"groupIds": [
				"0hBGJMZ0I2VeH40xqVwNA",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					15.061702818419864,
					-8.432612504889256
				]
			],
			"index": "b04",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 636,
			"versionNonce": 1018934507,
			"isDeleted": false,
			"id": "AFO-JvjSznVAgwYy2yrT7",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -678.2038252927618,
			"y": -75.61368004771026,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 7.833933521858124,
			"height": 7.923978734753133,
			"seed": 1060608523,
			"groupIds": [
				"0hBGJMZ0I2VeH40xqVwNA",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.09004521289493002,
					3.421718090007028
				],
				[
					7.244804877379701,
					-1.2297420961893428
				],
				[
					7.833933521858124,
					-4.502260644746105
				],
				[
					0,
					0
				]
			],
			"index": "b05",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 575,
			"versionNonce": 283893643,
			"isDeleted": false,
			"id": "qQlUCsfFLdUaC3no7Sgig",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -731.500292757444,
			"y": -106.75521418695558,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 64.08785503715862,
			"height": 52.46958891931114,
			"seed": 1626218667,
			"groupIds": [
				"SVpnVN44-ldIj95-0bRVb",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.1873913889975719,
					13.304788618825334
				],
				[
					32.60610168557199,
					32.980884463566966
				],
				[
					62.96350670317353,
					14.991311119803246
				],
				[
					64.08785503715862,
					0
				],
				[
					31.48175335158672,
					-19.488704455744177
				],
				[
					0,
					0
				]
			],
			"index": "b06",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 451,
			"versionNonce": 1325250091,
			"isDeleted": false,
			"id": "aRmJKNIdwAe8bQS2hCA8J",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -699.081582460878,
			"y": -75.08606944637273,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 7.882455739614875e-14,
			"height": 12.742614451832685,
			"seed": 593154891,
			"groupIds": [
				"SVpnVN44-ldIj95-0bRVb",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					7.882455739614875e-14,
					-12.742614451832685
				]
			],
			"index": "b07",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 467,
			"versionNonce": 635156683,
			"isDeleted": false,
			"id": "sNUA97iyMdy5sZ4fgYKnr",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -731.1255099794541,
			"y": -106.38043140896099,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 62.77611531417578,
			"height": 18.364356121758817,
			"seed": 1725444587,
			"groupIds": [
				"SVpnVN44-ldIj95-0bRVb",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					32.04392751857936,
					18.364356121758817
				],
				[
					62.77611531417578,
					0.9369569449877022
				]
			],
			"index": "b08",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 397,
			"versionNonce": 52455275,
			"isDeleted": false,
			"id": "wClSAO43yaJepSBcxRRIr",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -696.2707116259116,
			"y": -81.6447680612851,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 15.740876675793366,
			"height": 8.432612504889239,
			"seed": 477150347,
			"groupIds": [
				"SVpnVN44-ldIj95-0bRVb",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					15.740876675793366,
					-8.432612504889239
				]
			],
			"index": "b09",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 709,
			"versionNonce": 1024868875,
			"isDeleted": false,
			"id": "6LR2TeRQJMa0_ZMgnywVc",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -677.8359445199953,
			"y": -93.78956671309203,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 6.628399925020281,
			"height": 7.5623186557015245,
			"seed": 803140395,
			"groupIds": [
				"SVpnVN44-ldIj95-0bRVb",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.09004521289493002,
					3.4217180900070265
				],
				[
					6.477338418547706,
					-0.358701624107918
				],
				[
					6.628399925020281,
					-4.140600565694498
				],
				[
					0,
					0
				]
			],
			"index": "b0A",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 606,
			"versionNonce": 2092419243,
			"isDeleted": false,
			"id": "b3WOinJcLrX0JB0gbJplG",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -731.6417923777133,
			"y": -124.18061373993947,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 64.08785503715862,
			"height": 52.46958891931114,
			"seed": 831346123,
			"groupIds": [
				"-CGtLD-_kaviM_6Kp0s8e",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.1873913889975719,
					13.304788618825334
				],
				[
					32.60610168557199,
					32.980884463566966
				],
				[
					62.96350670317353,
					14.991311119803246
				],
				[
					64.08785503715862,
					0
				],
				[
					31.48175335158672,
					-19.488704455744177
				],
				[
					0,
					0
				]
			],
			"index": "b0B",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 482,
			"versionNonce": 1739553611,
			"isDeleted": false,
			"id": "Up1DKdVbBsN2LUE-8DgeB",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -699.2230820811344,
			"y": -92.51146899935753,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 7.882455739614875e-14,
			"height": 12.742614451832685,
			"seed": 1083597931,
			"groupIds": [
				"-CGtLD-_kaviM_6Kp0s8e",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					7.882455739614875e-14,
					-12.742614451832685
				]
			],
			"index": "b0C",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 498,
			"versionNonce": 173529579,
			"isDeleted": false,
			"id": "wvKmEHo5BJxJrnYu-rcRJ",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -731.267009599711,
			"y": -123.80583096194556,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 62.77611531417578,
			"height": 18.364356121758817,
			"seed": 885301003,
			"groupIds": [
				"-CGtLD-_kaviM_6Kp0s8e",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					32.04392751857936,
					18.364356121758817
				],
				[
					62.77611531417578,
					0.9369569449877022
				]
			],
			"index": "b0D",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 428,
			"versionNonce": 29058187,
			"isDeleted": false,
			"id": "Ce8CuOsGwOf-3N4ZYK7_K",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -696.4122112461721,
			"y": -99.07016761427116,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 15.740876675793366,
			"height": 8.432612504889239,
			"seed": 143820203,
			"groupIds": [
				"-CGtLD-_kaviM_6Kp0s8e",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					15.740876675793366,
					-8.432612504889239
				]
			],
			"index": "b0E",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 734,
			"versionNonce": 1704237867,
			"isDeleted": false,
			"id": "ML4mxwOc0UZZmmP94LO_k",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -677.9774441402596,
			"y": -111.21496626607649,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 7.2311667234391175,
			"height": 7.44176529601784,
			"seed": 53123147,
			"groupIds": [
				"-CGtLD-_kaviM_6Kp0s8e",
				"46lBEZVXYkl8D2_aar0v1",
				"gJULZNFK1F1pJaGM5DBXa"
			],
			"boundElements": [],
			"updated": 1795273091181,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					0.09004521289493002,
					3.4217180900070265
				],
				[
					6.838998497598899,
					-0.2381482644239587
				],
				[
					7.2311667234391175,
					-4.020047206010814
				],
				[
					0,
					0
				]
			],
			"index": "b0F",
			"frameId": null,
			"roundness": null,
			"created": 1795273062020,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "rectangle",
			"version": 411,
			"versionNonce": 1176477125,
			"isDeleted": false,
			"id": "ckgEFYi4R9nOPy86JzYmr",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 671.3868839459433,
			"y": -126.21316059264502,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 58.14103866046347,
			"height": 38.76069244030904,
			"seed": 1507247595,
			"groupIds": [
				"W3SPKIWI9zv5idWC2t5Bu"
			],
			"boundElements": [
				{
					"id": "xegH4JDK",
					"type": "arrow"
				}
			],
			"updated": 1795273165482,
			"index": "b0G",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795273063253,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 524,
			"versionNonce": 1652760645,
			"isDeleted": false,
			"id": "pJg9tl3Gg2v6mCrxbWFIR",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 665.8415750915751,
			"y": -83.13819527582093,
			"strokeColor": "#343a40",
			"backgroundColor": "#ced4da",
			"width": 68.31684981684984,
			"height": 9.351355868465966,
			"seed": 1518129291,
			"groupIds": [
				"W3SPKIWI9zv5idWC2t5Bu"
			],
			"boundElements": [
				{
					"id": "rbwNhe59",
					"type": "arrow"
				}
			],
			"updated": 1795273207994,
			"index": "b0H",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795273063253,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 690,
			"versionNonce": 1078767147,
			"isDeleted": false,
			"id": "c534T9j5Z_smvmIKHskk3",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 716.2093826976678,
			"y": -79.7137550986359,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 2068350763,
			"groupIds": [
				"W3SPKIWI9zv5idWC2t5Bu"
			],
			"boundElements": [],
			"updated": 1795273066158,
			"index": "b0I",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795273063253,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 792,
			"versionNonce": 42709195,
			"isDeleted": false,
			"id": "4MGchuAObeJ7wlqwWungH",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 694.5212615754978,
			"y": -86.84800546777156,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 12.241641915449078,
			"height": 2.3597905067140177,
			"seed": 44329419,
			"groupIds": [
				"W3SPKIWI9zv5idWC2t5Bu"
			],
			"boundElements": [],
			"updated": 1795273066158,
			"index": "b0J",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795273063253,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "rectangle",
			"version": 1118,
			"versionNonce": 923885419,
			"isDeleted": false,
			"id": "HJiUGDgg0I876xOk8vOx_",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 676.3800515946284,
			"y": -121.72893452218939,
			"strokeColor": "#343a40",
			"backgroundColor": "#343a40",
			"width": 48.22892577732466,
			"height": 30.250725686721108,
			"seed": 95090795,
			"groupIds": [
				"W3SPKIWI9zv5idWC2t5Bu"
			],
			"boundElements": [],
			"updated": 1795273066158,
			"index": "b0K",
			"frameId": null,
			"roundness": {
				"type": 1
			},
			"created": 1795273063253,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 2867,
			"versionNonce": 1629913771,
			"isDeleted": false,
			"id": "j2B8NOP0z-X0m0f-o2gXL",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -29.986817117504472,
			"y": -109.74096939584835,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.51988661992566,
			"height": 42.52159828877349,
			"seed": 1355500555,
			"groupIds": [
				"4NKjw4ioKCa2vBKkBCmql"
			],
			"boundElements": [],
			"updated": 1795273097997,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-3.492407928616922,
					3.186056355930977
				],
				[
					-3.7374891867654236,
					7.5668838453363545
				],
				[
					-3.2487919337338624,
					17.707120901232642
				],
				[
					-1.9606500651884953,
					23.03763826596361
				],
				[
					1.1958700809232037,
					27.142749339952157
				],
				[
					5.800575559070293,
					31.3549418655951
				],
				[
					11.452762075121491,
					34.05767874466663
				],
				[
					18.01347247391849,
					35.904404318762595
				],
				[
					28.061804058008835,
					37.12981060950537
				],
				[
					37.86505438395099,
					36.70091840774548
				],
				[
					48.83244068609838,
					33.88523242218446
				],
				[
					57.62582976962708,
					28.947659408082156
				],
				[
					62.98515071254394,
					22.51500901331588
				],
				[
					63.78239743316023,
					17.58458027215863
				],
				[
					63.75176227589162,
					3.1554211986624443
				],
				[
					61.39285516621165,
					0.06127031453706655
				],
				[
					53.305173647309594,
					-1.2254062907428291
				],
				[
					12.31533322196453,
					-5.391787679268121
				],
				[
					0,
					0
				]
			],
			"index": "b0L",
			"frameId": null,
			"roundness": {
				"type": 2
			},
			"created": 1795273094781,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "ellipse",
			"version": 1034,
			"versionNonce": 999725445,
			"isDeleted": false,
			"id": "hrFs2fqxnQth4gy3pc3XO",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": -33.98831448232846,
			"y": -127.38884121365702,
			"strokeColor": "#495057",
			"backgroundColor": "#ced4da",
			"width": 67.97662896465694,
			"height": 42.710979260978974,
			"seed": 691770027,
			"groupIds": [
				"4NKjw4ioKCa2vBKkBCmql"
			],
			"boundElements": [
				{
					"id": "9exhc0WQ",
					"type": "arrow"
				},
				{
					"id": "xegH4JDK",
					"type": "arrow"
				}
			],
			"updated": 1795273164311,
			"index": "b0M",
			"frameId": null,
			"roundness": null,
			"created": 1795273094781,
			"link": null,
			"hasTextLink": false,
			"locked": false
		},
		{
			"type": "line",
			"version": 2257,
			"versionNonce": 434115563,
			"isDeleted": false,
			"id": "_vmQwJj8jDFaGv-SeWyCF",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -9.088742420986875,
			"y": -108.98216819462748,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.679910465140814,
			"height": 12.67339451086911,
			"seed": 623510859,
			"groupIds": [
				"4NKjw4ioKCa2vBKkBCmql"
			],
			"boundElements": [],
			"updated": 1795273097997,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-7.746360818647345,
					-6.278424194165094
				],
				[
					-11.670181423616022,
					-4.003483654025771
				],
				[
					-11.756313474661507,
					-12.67339451086911
				],
				[
					-0.8348680936116399,
					-11.87656218528622
				],
				[
					-4.506171432839819,
					-9.045871827168456
				],
				[
					4.923596990479309,
					-2.355297308908259
				],
				[
					0,
					0
				]
			],
			"index": "b0N",
			"frameId": null,
			"roundness": null,
			"created": 1795273094781,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2111,
			"versionNonce": 673996427,
			"isDeleted": false,
			"id": "knsrXZnZK76727GQm197h",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 14.577379923598471,
			"y": -90.87672509240114,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 200352747,
			"groupIds": [
				"4NKjw4ioKCa2vBKkBCmql"
			],
			"boundElements": [],
			"updated": 1795273097997,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					-8.53284305418864,
					-6.693352352311601
				],
				[
					-12.383586688951164,
					-3.2431634395556355
				],
				[
					-12.468114622489345,
					-12.96922317330706
				],
				[
					-1.7500695033443732,
					-12.187230999193366
				],
				[
					-5.35299873688629,
					-9.409259227318111
				],
				[
					3.6474801672648143,
					-3.3506298140325192
				],
				[
					0,
					0
				]
			],
			"index": "b0O",
			"frameId": null,
			"roundness": null,
			"created": 1795273094781,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2326,
			"versionNonce": 1205228843,
			"isDeleted": false,
			"id": "Uffrn3AG71iqCJIgly-Tq",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 3.141592653589793,
			"x": -16.22909728908286,
			"y": -91.5328355367731,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 1436249739,
			"groupIds": [
				"4NKjw4ioKCa2vBKkBCmql"
			],
			"boundElements": [],
			"updated": 1795273097997,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					8.53284305418862,
					-6.693352352311617
				],
				[
					12.38358668895114,
					-3.2431634395556337
				],
				[
					12.468114622489335,
					-12.96922317330706
				],
				[
					1.7500695033443556,
					-12.187230999193353
				],
				[
					5.352998736886278,
					-9.409259227318092
				],
				[
					-3.6474801672648236,
					-3.3506298140325406
				],
				[
					0,
					0
				]
			],
			"index": "b0P",
			"frameId": null,
			"roundness": null,
			"created": 1795273094781,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"type": "line",
			"version": 2371,
			"versionNonce": 1481144267,
			"isDeleted": false,
			"id": "1VEyurnRK8tD0YAxp3Fzr",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"angle": 0,
			"x": 4.300743203832951,
			"y": -107.73817716171565,
			"strokeColor": "#495057",
			"backgroundColor": "#495057",
			"width": 16.11559478975416,
			"height": 12.96922317330706,
			"seed": 350446891,
			"groupIds": [
				"4NKjw4ioKCa2vBKkBCmql"
			],
			"boundElements": [],
			"updated": 1795273097997,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					8.53284305418862,
					-6.693352352311617
				],
				[
					12.38358668895114,
					-3.2431634395556337
				],
				[
					12.468114622489335,
					-12.96922317330706
				],
				[
					1.7500695033443556,
					-12.187230999193353
				],
				[
					5.352998736886278,
					-9.409259227318092
				],
				[
					-3.6474801672648236,
					-3.3506298140325406
				],
				[
					0,
					0
				]
			],
			"index": "b0Q",
			"frameId": null,
			"roundness": null,
			"created": 1795273094781,
			"link": null,
			"hasTextLink": false,
			"locked": false,
			"polygon": false
		},
		{
			"id": "9exhc0WQ",
			"type": "arrow",
			"x": -657.340909090909,
			"y": -100.1828435450097,
			"width": 615.3525946085806,
			"height": 5.846236940231734,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0R",
			"roundness": {
				"type": 2
			},
			"seed": 1553940747,
			"version": 50,
			"versionNonce": 1387095787,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "JM7kr5bN"
				}
			],
			"updated": 1795273162111,
			"created": 1795273101926,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					615.3525946085806,
					-5.846236940231734
				]
			],
			"startBinding": {
				"elementId": "FhJxNdKD5B6NvaR-2Z8c1",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "hrFs2fqxnQth4gy3pc3XO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false
		},
		{
			"id": "JM7kr5bN",
			"type": "text",
			"x": -400.10456845165777,
			"y": -115.60596201512557,
			"width": 100.87991333007812,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0S",
			"roundness": null,
			"seed": 1657431525,
			"version": 78,
			"versionNonce": 1190307915,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273161265,
			"created": 1795273103972,
			"locked": false,
			"text": "IP/packet",
			"rawText": "IP/packet",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "9exhc0WQ",
			"originalText": "IP/packet",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": 0.5,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "xegH4JDK",
			"type": "arrow",
			"x": 41.98831448232848,
			"y": -106.02908048524144,
			"width": 621.3985694636148,
			"height": 0.7998578180050373,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0T",
			"roundness": {
				"type": 2
			},
			"seed": 2077916005,
			"version": 43,
			"versionNonce": 969462475,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "A0i3JMXy"
				}
			],
			"updated": 1795273170290,
			"created": 1795273164311,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					621.3985694636148,
					-0.7998578180050373
				]
			],
			"startBinding": {
				"elementId": "hrFs2fqxnQth4gy3pc3XO",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "ckgEFYi4R9nOPy86JzYmr",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false
		},
		{
			"id": "A0i3JMXy",
			"type": "text",
			"x": 302.2476425490968,
			"y": -118.92900939424395,
			"width": 100.87991333007812,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0U",
			"roundness": null,
			"seed": 793724139,
			"version": 19,
			"versionNonce": 1106957157,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273170290,
			"created": 1795273166061,
			"locked": false,
			"text": "IP/packet",
			"rawText": "IP/packet",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xegH4JDK",
			"originalText": "IP/packet",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": 0.5,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "ZrmktsO3",
			"type": "rectangle",
			"x": -169,
			"y": 60,
			"width": 338,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7HVWNohZ"
				},
				{
					"id": "nmqpAxk2",
					"type": "arrow"
				},
				{
					"id": "rbwNhe59",
					"type": "arrow"
				},
				{
					"id": "LcvmzOww",
					"type": "arrow"
				},
				{
					"id": "SG1ZKi81",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 1599416180,
			"versionNonce": 372452043,
			"version": 1,
			"index": "b0V",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "7HVWNohZ",
			"type": "text",
			"x": -151.68594360351562,
			"y": 73,
			"width": 303.37188720703125,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0W",
			"roundness": null,
			"seed": 390042955,
			"version": 182,
			"versionNonce": 414263243,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273585748,
			"created": 1795273172760,
			"locked": false,
			"text": "TCP/UDP - Port",
			"rawText": "TCP/UDP - Port",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZrmktsO3",
			"originalText": "TCP/UDP - Port",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "nmqpAxk2",
			"type": "arrow",
			"x": -691.078303089344,
			"y": -50.490990778211184,
			"width": 516.078303089344,
			"height": 145.50146785377166,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0X",
			"roundness": {
				"type": 2
			},
			"seed": 308898533,
			"version": 69,
			"versionNonce": 1961004619,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342963,
			"created": 1795273201644,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					174.13280877116213,
					117.19847262256894
				],
				[
					516.078303089344,
					145.50146785377166
				]
			],
			"startBinding": {
				"elementId": "FhJxNdKD5B6NvaR-2Z8c1",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "ZrmktsO3",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "rbwNhe59",
			"type": "arrow",
			"x": 691.9919950951817,
			"y": -67.78683940735496,
			"width": 516.9919950951817,
			"height": 162.7376805852008,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0Y",
			"roundness": {
				"type": 2
			},
			"seed": 124095013,
			"version": 67,
			"versionNonce": 1169198315,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342965,
			"created": 1795273207993,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-175.0375544999435,
					131.03515152588398
				],
				[
					-516.9919950951817,
					162.7376805852008
				]
			],
			"startBinding": {
				"elementId": "pJg9tl3Gg2v6mCrxbWFIR",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "ZrmktsO3",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "6sKT4t2W",
			"type": "rectangle",
			"x": -576,
			"y": 241,
			"width": 290,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7HyRNM79"
				},
				{
					"id": "BKBvWkdh",
					"type": "arrow"
				},
				{
					"id": "LcvmzOww",
					"type": "arrow"
				},
				{
					"id": "nB6nhddd",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 838056228,
			"versionNonce": 1777884722,
			"version": 1,
			"index": "b0Z",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "7HyRNM79",
			"type": "text",
			"x": -543.4059524536133,
			"y": 254,
			"width": 224.81190490722656,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0a",
			"roundness": null,
			"seed": 1832889637,
			"version": 127,
			"versionNonce": 584273579,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273553254,
			"created": 1795273237204,
			"locked": false,
			"text": "Why need ports?",
			"rawText": "Why need ports?",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6sKT4t2W",
			"originalText": "Why need ports?",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "v7lsDbcw",
			"type": "rectangle",
			"x": -1141,
			"y": 412,
			"width": 638,
			"height": 131,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jqh4nchE"
				},
				{
					"id": "BKBvWkdh",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 354808676,
			"versionNonce": 1227012557,
			"version": 1,
			"index": "b0b",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "jqh4nchE",
			"type": "text",
			"x": -1136,
			"y": 425,
			"width": 517.3771362304688,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0c",
			"roundness": null,
			"seed": 1984414027,
			"version": 674,
			"versionNonce": 1510218251,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342973,
			"created": 1795273268703,
			"locked": false,
			"text": "Client side: 1 máy chạy nhiều ứng dụng\n-> Port là cổng để phân biệt đầu nhận\ndữ liệu của các ứng dụng",
			"rawText": "Client side: 1 máy chạy nhiều ứng dụng\n-> Port là cổng để phân biệt đầu nhận\ndữ liệu của các ứng dụng",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "v7lsDbcw",
			"originalText": "Client side: 1 máy chạy nhiều ứng dụng\n-> Port là cổng để phân biệt đầu nhận\ndữ liệu của các ứng dụng",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BKBvWkdh",
			"type": "arrow",
			"x": -452.2963745454545,
			"y": 308,
			"width": 350.09156545454533,
			"height": 98.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0d",
			"roundness": {
				"type": 2
			},
			"seed": 1538255941,
			"version": 156,
			"versionNonce": 1071616203,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342971,
			"created": 1795273369581,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-350.09156545454533,
					98.5
				]
			],
			"startBinding": {
				"elementId": "6sKT4t2W",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "v7lsDbcw",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "LcvmzOww",
			"type": "arrow",
			"x": -23.475552727272643,
			"y": 137,
			"width": 383.98609454545453,
			"height": 98,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0e",
			"roundness": {
				"type": 2
			},
			"seed": 534450571,
			"version": 39,
			"versionNonce": 1434826635,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342967,
			"created": 1795273552206,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					-383.98609454545453,
					98
				]
			],
			"startBinding": {
				"elementId": "ZrmktsO3",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "6sKT4t2W",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "rf87038J",
			"type": "rectangle",
			"x": 549,
			"y": 241,
			"width": 402,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZTz1wf8l"
				},
				{
					"id": "SG1ZKi81",
					"type": "arrow"
				},
				{
					"id": "t1dfP4GP",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 1289545639,
			"versionNonce": 30972419,
			"version": 1,
			"index": "b0f",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "ZTz1wf8l",
			"type": "text",
			"x": 592.1780548095703,
			"y": 254,
			"width": 315.6438903808594,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0g",
			"roundness": null,
			"seed": 1905732075,
			"version": 65,
			"versionNonce": 1204646597,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273814915,
			"created": 1795273556818,
			"locked": false,
			"text": "Port: 16 bit 0-> 65535",
			"rawText": "Port: 16 bit 0-> 65535",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "rf87038J",
			"originalText": "Port: 16 bit 0-> 65535",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "SG1ZKi81",
			"type": "arrow",
			"x": 40.94324000000002,
			"y": 137,
			"width": 668.18752,
			"height": 98,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0h",
			"roundness": {
				"type": 2
			},
			"seed": 1821033451,
			"version": 39,
			"versionNonce": 1848287403,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342976,
			"created": 1795273585748,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					668.18752,
					98
				]
			],
			"startBinding": {
				"elementId": "ZrmktsO3",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "rf87038J",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "g1dTorWL",
			"type": "rectangle",
			"x": 359,
			"y": 412,
			"width": 782,
			"height": 131,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WoNBr0qc"
				},
				{
					"id": "t1dfP4GP",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 1019699007,
			"versionNonce": 524610514,
			"version": 1,
			"index": "b0i",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "WoNBr0qc",
			"type": "text",
			"x": 364,
			"y": 425,
			"width": 647.287841796875,
			"height": 105,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0j",
			"roundness": null,
			"seed": 649236485,
			"version": 228,
			"versionNonce": 787788267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342978,
			"created": 1795273753980,
			"locked": false,
			"text": "Socket = IP:port\nMỗi kết nối được xác định bằng 5-tuple\n(giao thức, Src IP, Src port, Dst IP, Dst port)",
			"rawText": "Socket = IP:port\nMỗi kết nối được xác định bằng 5-tuple\n(giao thức, Src IP, Src port, Dst IP, Dst port)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "g1dTorWL",
			"originalText": "Socket = IP:port\nMỗi kết nối được xác định bằng 5-tuple\n(giao thức, Src IP, Src port, Dst IP, Dst port)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "t1dfP4GP",
			"type": "arrow",
			"x": 750.0422727272728,
			"y": 308,
			"width": 0.03402727272703032,
			"height": 98.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0k",
			"roundness": {
				"type": 2
			},
			"seed": 1186385061,
			"version": 44,
			"versionNonce": 1426543435,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342978,
			"created": 1795273814915,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					0.03402727272703032,
					98.5
				]
			],
			"startBinding": {
				"elementId": "rf87038J",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "g1dTorWL",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "2MvQyGpl",
			"type": "rectangle",
			"x": -1141,
			"y": 1319.5,
			"width": 150,
			"height": 71,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "WFc99Ji3"
				},
				{
					"id": "R1jbJu5e",
					"type": "arrow"
				},
				{
					"id": "qMNYnVqj",
					"type": "arrow"
				},
				{
					"id": "rai8sGLS",
					"type": "arrow"
				},
				{
					"id": "EdDYPIas",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 1,
			"seed": 1062240842,
			"versionNonce": 2034044486,
			"version": 1,
			"index": "b0l",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "WFc99Ji3",
			"type": "text",
			"x": -1105.3119888305664,
			"y": 1332.5,
			"width": 78.62397766113281,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0m",
			"roundness": null,
			"seed": 482527941,
			"version": 73,
			"versionNonce": 494158149,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274358863,
			"created": 1795273913339,
			"locked": false,
			"text": "TCP",
			"rawText": "TCP",
			"fontSize": 36,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "2MvQyGpl",
			"originalText": "TCP",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "BMsBCkot",
			"type": "rectangle",
			"x": -861,
			"y": 1128,
			"width": 738,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4qcNhf5c"
				},
				{
					"id": "R1jbJu5e",
					"type": "arrow"
				},
				{
					"id": "vfGfQJJR",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 1115210338,
			"versionNonce": 185707817,
			"version": 1,
			"index": "b0n",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "4qcNhf5c",
			"type": "text",
			"x": -796.4649047851562,
			"y": 1141,
			"width": 608.9298095703125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0o",
			"roundness": null,
			"seed": 1760981675,
			"version": 26,
			"versionNonce": 284062725,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795274358863,
			"created": 1795273936416,
			"locked": false,
			"text": "1. Connection-oriented — phải bắt tay trước",
			"rawText": "1. Connection-oriented — phải bắt tay trước",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "BMsBCkot",
			"originalText": "1. Connection-oriented — phải bắt tay trước",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "fcDOrHIP",
			"type": "rectangle",
			"x": -861,
			"y": 1259,
			"width": 562,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cuOaOjA9"
				},
				{
					"id": "qMNYnVqj",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 2023960738,
			"versionNonce": 1472500626,
			"version": 1,
			"index": "b0p",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "cuOaOjA9",
			"type": "text",
			"x": -808.2160339355469,
			"y": 1272,
			"width": 456.43206787109375,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0q",
			"roundness": null,
			"seed": 1737566443,
			"version": 25,
			"versionNonce": 1664733221,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273967656,
			"created": 1795273940176,
			"locked": false,
			"text": "2. Reliable — không mất byte nào",
			"rawText": "2. Reliable — không mất byte nào",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "fcDOrHIP",
			"originalText": "2. Reliable — không mất byte nào",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "jRmeA6mO",
			"type": "rectangle",
			"x": -861,
			"y": 1390,
			"width": 434,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "g9B6z84R"
				},
				{
					"id": "rai8sGLS",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 1894733234,
			"versionNonce": 1186720233,
			"version": 1,
			"index": "b0r",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "g9B6z84R",
			"type": "text",
			"x": -824.4300842285156,
			"y": 1403,
			"width": 360.86016845703125,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0s",
			"roundness": null,
			"seed": 408096005,
			"version": 6,
			"versionNonce": 222301771,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273962339,
			"created": 1795273943928,
			"locked": false,
			"text": "3. Ordered — đúng thứ tự",
			"rawText": "3. Ordered — đúng thứ tự",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jRmeA6mO",
			"originalText": "3. Ordered — đúng thứ tự",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "lwBVLuOJ",
			"type": "rectangle",
			"x": -861,
			"y": 1521,
			"width": 738,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1MipaSqD"
				},
				{
					"id": "EdDYPIas",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"roughness": 0,
			"seed": 853462380,
			"versionNonce": 1389568888,
			"version": 1,
			"index": "b0t",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "1MipaSqD",
			"type": "text",
			"x": -786.1000366210938,
			"y": 1534,
			"width": 588.2000732421875,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0u",
			"roundness": null,
			"seed": 705022571,
			"version": 26,
			"versionNonce": 1716481157,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795273966175,
			"created": 1795273952744,
			"locked": false,
			"text": "4. Flow control — không \"dìm chết\" receiver",
			"rawText": "4. Flow control — không \"dìm chết\" receiver",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "lwBVLuOJ",
			"originalText": "4. Flow control — không \"dìm chết\" receiver",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "R1jbJu5e",
			"type": "arrow",
			"x": -985,
			"y": 1345.9378230769232,
			"width": 118,
			"height": 178.36244615384635,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0v",
			"roundness": {
				"type": 2
			},
			"seed": 936623659,
			"version": 62,
			"versionNonce": 754793611,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342983,
			"created": 1795273957203,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118,
					-178.36244615384635
				]
			],
			"startBinding": {
				"elementId": "2MvQyGpl",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "BMsBCkot",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "qMNYnVqj",
			"type": "arrow",
			"x": -985,
			"y": 1351.983976923077,
			"width": 118,
			"height": 59.45475384615406,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0w",
			"roundness": {
				"type": 2
			},
			"seed": 835216139,
			"version": 58,
			"versionNonce": 2061202219,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342985,
			"created": 1795273959259,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118,
					-59.45475384615406
				]
			],
			"startBinding": {
				"elementId": "2MvQyGpl",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "fcDOrHIP",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "rai8sGLS",
			"type": "arrow",
			"x": -985,
			"y": 1358.030130769231,
			"width": 118,
			"height": 59.452938461538224,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0x",
			"roundness": {
				"type": 2
			},
			"seed": 222610091,
			"version": 43,
			"versionNonce": 1761203659,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342987,
			"created": 1795273961324,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118,
					59.452938461538224
				]
			],
			"startBinding": {
				"elementId": "2MvQyGpl",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "jRmeA6mO",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "EdDYPIas",
			"type": "arrow",
			"x": -985,
			"y": 1364.0762846153848,
			"width": 118,
			"height": 178.3606307692305,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0y",
			"roundness": {
				"type": 2
			},
			"seed": 367660587,
			"version": 72,
			"versionNonce": 1450370155,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342989,
			"created": 1795273963397,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118,
					178.3606307692305
				]
			],
			"startBinding": {
				"elementId": "2MvQyGpl",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "lwBVLuOJ",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "vfGfQJJR",
			"type": "arrow",
			"x": -117,
			"y": 1158.5058184615384,
			"width": 118.5,
			"height": 0.005560384615364455,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b0z",
			"roundness": {
				"type": 2
			},
			"seed": 462662693,
			"version": 94,
			"versionNonce": 1527848715,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342992,
			"created": 1795274052726,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					118.5,
					-0.005560384615364455
				]
			],
			"startBinding": {
				"elementId": "BMsBCkot",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "AFcoACpP",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.2898395721925134
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"hasTextLink": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "UETFqS8q",
			"type": "rectangle",
			"x": 7,
			"y": 3248,
			"width": 1400,
			"height": 1987,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b10",
			"roundness": {
				"type": 3
			},
			"seed": 1875214728,
			"version": 1,
			"versionNonce": 1504683971,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "DUAPGn2u",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1aiCLZz9",
			"type": "rectangle",
			"x": 1607,
			"y": 3248,
			"width": 2640,
			"height": 1987,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b11",
			"roundness": {
				"type": 3
			},
			"seed": 1024944211,
			"version": 1,
			"versionNonce": 1968288109,
			"isDeleted": false,
			"boundElements": [
				{
					"id": "clnSkIJn",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qH07cg0h",
			"type": "line",
			"x": 307,
			"y": 996,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b12",
			"roundness": null,
			"seed": 225035081,
			"version": 1,
			"versionNonce": 470902953,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "kQKMgg49",
			"type": "line",
			"x": 307,
			"y": 1099,
			"width": 0,
			"height": 23,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b13",
			"roundness": null,
			"seed": 240624395,
			"version": 1,
			"versionNonce": 1330472828,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					23
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "JynQZzgA",
			"type": "line",
			"x": 307,
			"y": 1199,
			"width": 0,
			"height": 273,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b14",
			"roundness": null,
			"seed": 1098867204,
			"version": 1,
			"versionNonce": 143229073,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					273
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "6OoIlNiq",
			"type": "line",
			"x": 307,
			"y": 1549,
			"width": 0,
			"height": 223,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b15",
			"roundness": null,
			"seed": 1869843938,
			"version": 1,
			"versionNonce": 752943670,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					223
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "jJPRgkZy",
			"type": "line",
			"x": 1107,
			"y": 996,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b16",
			"roundness": null,
			"seed": 531910788,
			"version": 1,
			"versionNonce": 104795873,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "B2hJprKC",
			"type": "line",
			"x": 1107,
			"y": 1099,
			"width": 0,
			"height": 193,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b17",
			"roundness": null,
			"seed": 1209091506,
			"version": 1,
			"versionNonce": 1461630261,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					193
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "jhkS5ODB",
			"type": "line",
			"x": 1107,
			"y": 1369,
			"width": 0,
			"height": 283,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b18",
			"roundness": null,
			"seed": 1740968133,
			"version": 1,
			"versionNonce": 52077772,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					283
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "ktMh3Ljk",
			"type": "line",
			"x": 1107,
			"y": 1729,
			"width": 0,
			"height": 43,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b19",
			"roundness": null,
			"seed": 1729361096,
			"version": 1,
			"versionNonce": 124943703,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					43
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "QwZGdPgx",
			"type": "line",
			"x": 1887,
			"y": 996,
			"width": 0,
			"height": 653,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1A",
			"roundness": null,
			"seed": 1195822274,
			"version": 1,
			"versionNonce": 2090331580,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					653
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "OcaPPhIV",
			"type": "line",
			"x": 1887,
			"y": 1726,
			"width": 0,
			"height": 6,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1B",
			"roundness": null,
			"seed": 224760164,
			"version": 1,
			"versionNonce": 1825745049,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					6
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "GamJ8rdx",
			"type": "line",
			"x": 1887,
			"y": 1824,
			"width": 0,
			"height": 545,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1C",
			"roundness": null,
			"seed": 1453714460,
			"version": 1,
			"versionNonce": 1919652226,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					545
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "q29nqMBE",
			"type": "line",
			"x": 1887,
			"y": 2446,
			"width": 0,
			"height": 472,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1D",
			"roundness": null,
			"seed": 1433570750,
			"version": 1,
			"versionNonce": 377689749,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					472
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "OeOrpXra",
			"type": "line",
			"x": 2507,
			"y": 996,
			"width": 0,
			"height": 653,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1E",
			"roundness": null,
			"seed": 934217648,
			"version": 1,
			"versionNonce": 45776134,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					653
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "tNMW0UXY",
			"type": "line",
			"x": 2507,
			"y": 1726,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1F",
			"roundness": null,
			"seed": 577205826,
			"version": 1,
			"versionNonce": 1777345264,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "CIaLmEcH",
			"type": "line",
			"x": 2507,
			"y": 1807,
			"width": 0,
			"height": 362,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1G",
			"roundness": null,
			"seed": 1410029052,
			"version": 1,
			"versionNonce": 697631451,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					362
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "z9ZMmyjb",
			"type": "line",
			"x": 2507,
			"y": 2246,
			"width": 0,
			"height": 672,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1H",
			"roundness": null,
			"seed": 1575715416,
			"version": 1,
			"versionNonce": 843722,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					672
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "MqynWrUX",
			"type": "line",
			"x": 3307,
			"y": 996,
			"width": 0,
			"height": 143,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1I",
			"roundness": null,
			"seed": 1456604580,
			"version": 1,
			"versionNonce": 873628826,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					143
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "BtHn07C0",
			"type": "line",
			"x": 3307,
			"y": 1216,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1J",
			"roundness": null,
			"seed": 588052114,
			"version": 1,
			"versionNonce": 1559930151,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "5OQYsvPz",
			"type": "line",
			"x": 3307,
			"y": 1297,
			"width": 0,
			"height": 602,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1K",
			"roundness": null,
			"seed": 302611122,
			"version": 1,
			"versionNonce": 460838340,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					602
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "VsHZAFVE",
			"type": "line",
			"x": 3307,
			"y": 1976,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1L",
			"roundness": null,
			"seed": 786912276,
			"version": 1,
			"versionNonce": 1397648363,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "x2th8sT2",
			"type": "line",
			"x": 3307,
			"y": 2057,
			"width": 0,
			"height": 312,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1M",
			"roundness": null,
			"seed": 2028909916,
			"version": 1,
			"versionNonce": 18308881,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					312
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "ZNfWIeHv",
			"type": "line",
			"x": 3307,
			"y": 2481,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1N",
			"roundness": null,
			"seed": 622645655,
			"version": 1,
			"versionNonce": 1577736757,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "UeDiMrnn",
			"type": "line",
			"x": 3307,
			"y": 2562,
			"width": 0,
			"height": 356,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1O",
			"roundness": null,
			"seed": 216658462,
			"version": 1,
			"versionNonce": 1598131203,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					356
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "3Cz09yeY",
			"type": "line",
			"x": 3907,
			"y": 996,
			"width": 0,
			"height": 413,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1P",
			"roundness": null,
			"seed": 510005031,
			"version": 1,
			"versionNonce": 840034877,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					413
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "rHWvQM5r",
			"type": "line",
			"x": 3907,
			"y": 1521,
			"width": 0,
			"height": 6,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1Q",
			"roundness": null,
			"seed": 1973919669,
			"version": 1,
			"versionNonce": 724943116,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					6
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "SpXNPwaV",
			"type": "line",
			"x": 3907,
			"y": 1619,
			"width": 0,
			"height": 1062,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1R",
			"roundness": null,
			"seed": 731451233,
			"version": 1,
			"versionNonce": 465419320,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1062
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "W5cq2Lsm",
			"type": "line",
			"x": 3907,
			"y": 2758,
			"width": 0,
			"height": 6,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1S",
			"roundness": null,
			"seed": 1134198945,
			"version": 1,
			"versionNonce": 1508179370,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					6
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "DDYp2ORy",
			"type": "line",
			"x": 3907,
			"y": 2906,
			"width": 0,
			"height": 12,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b1T",
			"roundness": null,
			"seed": 1180364059,
			"version": 1,
			"versionNonce": 1905281470,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					12
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "lkWvYAgk",
			"type": "line",
			"x": 307,
			"y": 3356,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1U",
			"roundness": null,
			"seed": 311866167,
			"version": 1,
			"versionNonce": 1285352491,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "aAFQyW1E",
			"type": "line",
			"x": 307,
			"y": 3459,
			"width": 0,
			"height": 43,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1V",
			"roundness": null,
			"seed": 1006369721,
			"version": 1,
			"versionNonce": 947404564,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					43
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "5zwmsT2b",
			"type": "line",
			"x": 307,
			"y": 3579,
			"width": 0,
			"height": 466,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1W",
			"roundness": null,
			"seed": 894407419,
			"version": 1,
			"versionNonce": 2130165478,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					466
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "Q8sGk2yb",
			"type": "line",
			"x": 307,
			"y": 4122,
			"width": 0,
			"height": 384,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1X",
			"roundness": null,
			"seed": 1614358370,
			"version": 1,
			"versionNonce": 1773240416,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					384
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "YQXyxeno",
			"type": "line",
			"x": 307,
			"y": 4583,
			"width": 0,
			"height": 138,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1Y",
			"roundness": null,
			"seed": 1210185622,
			"version": 1,
			"versionNonce": 1832970733,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					138
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "Gm5wx8eF",
			"type": "line",
			"x": 307,
			"y": 4798,
			"width": 0,
			"height": 94,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1Z",
			"roundness": null,
			"seed": 1501122518,
			"version": 1,
			"versionNonce": 903077825,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					94
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "qr0IKkHI",
			"type": "line",
			"x": 307,
			"y": 4969,
			"width": 0,
			"height": 236,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1a",
			"roundness": null,
			"seed": 442219019,
			"version": 1,
			"versionNonce": 1232757892,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					236
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "JdwNqyll",
			"type": "line",
			"x": 1107,
			"y": 3356,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1b",
			"roundness": null,
			"seed": 53681150,
			"version": 1,
			"versionNonce": 706043822,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "5x6SsCSo",
			"type": "line",
			"x": 1107,
			"y": 3459,
			"width": 0,
			"height": 307,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1c",
			"roundness": null,
			"seed": 458357714,
			"version": 1,
			"versionNonce": 516355490,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					307
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "gf1Uyq0h",
			"type": "line",
			"x": 1107,
			"y": 3843,
			"width": 0,
			"height": 422,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1d",
			"roundness": null,
			"seed": 825728051,
			"version": 1,
			"versionNonce": 2083203603,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					422
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "ARrlH4KM",
			"type": "line",
			"x": 1107,
			"y": 4342,
			"width": 0,
			"height": 379,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1e",
			"roundness": null,
			"seed": 466216751,
			"version": 1,
			"versionNonce": 65575684,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					379
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "rV0Levgb",
			"type": "line",
			"x": 1107,
			"y": 4798,
			"width": 0,
			"height": 407,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b1f",
			"roundness": null,
			"seed": 827720597,
			"version": 1,
			"versionNonce": 1950411771,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					407
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "1JLO4gUZ",
			"type": "line",
			"x": 1887,
			"y": 3356,
			"width": 0,
			"height": 259,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1g",
			"roundness": null,
			"seed": 898684506,
			"version": 1,
			"versionNonce": 1321469585,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					259
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "JeKNn3WX",
			"type": "line",
			"x": 1887,
			"y": 3727,
			"width": 0,
			"height": 6,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1h",
			"roundness": null,
			"seed": 1340634780,
			"version": 1,
			"versionNonce": 1135152199,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					6
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "CsF5DpaO",
			"type": "line",
			"x": 1887,
			"y": 3825,
			"width": 0,
			"height": 1380,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1i",
			"roundness": null,
			"seed": 1075805397,
			"version": 1,
			"versionNonce": 321366173,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					1380
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "k3ZV7Ygg",
			"type": "line",
			"x": 2507,
			"y": 3356,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1j",
			"roundness": null,
			"seed": 1255654554,
			"version": 1,
			"versionNonce": 583187544,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "VS5GwYgv",
			"type": "line",
			"x": 2507,
			"y": 3459,
			"width": 0,
			"height": 156,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1k",
			"roundness": null,
			"seed": 1396202724,
			"version": 1,
			"versionNonce": 1175508975,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					156
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "dMcGYjKA",
			"type": "line",
			"x": 2507,
			"y": 3727,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1l",
			"roundness": null,
			"seed": 983986783,
			"version": 1,
			"versionNonce": 822886679,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "3fTP3nnU",
			"type": "line",
			"x": 2507,
			"y": 3808,
			"width": 0,
			"height": 377,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1m",
			"roundness": null,
			"seed": 437200832,
			"version": 1,
			"versionNonce": 800997437,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					377
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "lyHnN84L",
			"type": "line",
			"x": 2507,
			"y": 4262,
			"width": 0,
			"height": 543,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1n",
			"roundness": null,
			"seed": 1321635915,
			"version": 1,
			"versionNonce": 160858559,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					543
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "UU4LB9On",
			"type": "line",
			"x": 2507,
			"y": 4882,
			"width": 0,
			"height": 93,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1o",
			"roundness": null,
			"seed": 1459574836,
			"version": 1,
			"versionNonce": 2034124285,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					93
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "NQoKCo56",
			"type": "line",
			"x": 2507,
			"y": 5052,
			"width": 0,
			"height": 64,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1p",
			"roundness": null,
			"seed": 1302889857,
			"version": 1,
			"versionNonce": 2085739154,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					64
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "CsBZ1DMS",
			"type": "line",
			"x": 2507,
			"y": 5193,
			"width": 0,
			"height": 12,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1q",
			"roundness": null,
			"seed": 698308398,
			"version": 1,
			"versionNonce": 1897735677,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					12
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "gVMIYcrv",
			"type": "line",
			"x": 3307,
			"y": 3356,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1r",
			"roundness": null,
			"seed": 845362194,
			"version": 1,
			"versionNonce": 1529196561,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "Aok2yJA6",
			"type": "line",
			"x": 3307,
			"y": 3459,
			"width": 0,
			"height": 441,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1s",
			"roundness": null,
			"seed": 1163161470,
			"version": 1,
			"versionNonce": 1279238882,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					441
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "cDpZOgnp",
			"type": "line",
			"x": 3307,
			"y": 4012,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1t",
			"roundness": null,
			"seed": 1241694621,
			"version": 1,
			"versionNonce": 1729522423,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "dv2UA5G5",
			"type": "line",
			"x": 3307,
			"y": 4093,
			"width": 0,
			"height": 462,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1u",
			"roundness": null,
			"seed": 1617520180,
			"version": 1,
			"versionNonce": 964157791,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					462
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "idID170t",
			"type": "line",
			"x": 3307,
			"y": 4632,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1v",
			"roundness": null,
			"seed": 511029334,
			"version": 1,
			"versionNonce": 2037538163,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "ppC8yFWG",
			"type": "line",
			"x": 3307,
			"y": 4713,
			"width": 0,
			"height": 262,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1w",
			"roundness": null,
			"seed": 287496804,
			"version": 1,
			"versionNonce": 150282543,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					262
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "kpJiQbAS",
			"type": "line",
			"x": 3307,
			"y": 5052,
			"width": 0,
			"height": 4,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1x",
			"roundness": null,
			"seed": 2049065660,
			"version": 1,
			"versionNonce": 2049958731,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					4
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "8TSpZ9vC",
			"type": "line",
			"x": 3307,
			"y": 5133,
			"width": 0,
			"height": 72,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1y",
			"roundness": null,
			"seed": 1563017586,
			"version": 1,
			"versionNonce": 426546307,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					72
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "FIpZw7sA",
			"type": "line",
			"x": 3907,
			"y": 3356,
			"width": 0,
			"height": 26,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b1z",
			"roundness": null,
			"seed": 361826963,
			"version": 1,
			"versionNonce": 1520216990,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					26
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "6dObRCD4",
			"type": "line",
			"x": 3907,
			"y": 3494,
			"width": 0,
			"height": 691,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b20",
			"roundness": null,
			"seed": 1198308456,
			"version": 1,
			"versionNonce": 11220326,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					691
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "7zEZJN7Y",
			"type": "line",
			"x": 3907,
			"y": 4297,
			"width": 0,
			"height": 6,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b21",
			"roundness": null,
			"seed": 412195234,
			"version": 1,
			"versionNonce": 433200487,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					6
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "B3GUm6dP",
			"type": "line",
			"x": 3907,
			"y": 4420,
			"width": 0,
			"height": 785,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b22",
			"roundness": null,
			"seed": 1987345066,
			"version": 1,
			"versionNonce": 2091098155,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0,
					785
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "VyxnvtWJ",
			"type": "rectangle",
			"x": 157,
			"y": 927,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b23",
			"roundness": {
				"type": 3
			},
			"seed": 249394021,
			"version": 1,
			"versionNonce": 2095878849,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "FPDBUUqr"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "FPDBUUqr",
			"type": "text",
			"x": 264.5,
			"y": 940,
			"width": 85,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b24",
			"roundness": null,
			"seed": 522850852,
			"version": 1,
			"versionNonce": 1776369753,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Client",
			"rawText": "Client",
			"originalText": "Client",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "VyxnvtWJ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "jk2JJBVA",
			"type": "rectangle",
			"x": 957,
			"y": 927,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b25",
			"roundness": {
				"type": 3
			},
			"seed": 743919875,
			"version": 1,
			"versionNonce": 503124321,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nm1TTuh0"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "nm1TTuh0",
			"type": "text",
			"x": 1064.5,
			"y": 940,
			"width": 85,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b26",
			"roundness": null,
			"seed": 707396103,
			"version": 1,
			"versionNonce": 1095071503,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Server",
			"rawText": "Server",
			"originalText": "Server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jk2JJBVA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "p1GEpXIG",
			"type": "rectangle",
			"x": 197,
			"y": 1030,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b27",
			"roundness": {
				"type": 3
			},
			"seed": 729844585,
			"version": 1,
			"versionNonce": 286087273,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "X6QYpr6K"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "X6QYpr6K",
			"type": "text",
			"x": 252,
			"y": 1043,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b28",
			"roundness": null,
			"seed": 784267143,
			"version": 1,
			"versionNonce": 2005901976,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSED",
			"rawText": "CLOSED",
			"originalText": "CLOSED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "p1GEpXIG",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "xWyV18gN",
			"type": "rectangle",
			"x": 997,
			"y": 1030,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b29",
			"roundness": {
				"type": 3
			},
			"seed": 1013980361,
			"version": 1,
			"versionNonce": 686865951,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "GRg8pZXb"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "GRg8pZXb",
			"type": "text",
			"x": 1052,
			"y": 1043,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2A",
			"roundness": null,
			"seed": 284964912,
			"version": 1,
			"versionNonce": 807723057,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "LISTEN",
			"rawText": "LISTEN",
			"originalText": "LISTEN",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "xWyV18gN",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "wzdp25B8",
			"type": "rectangle",
			"x": 565.5,
			"y": 1034.5,
			"width": 283,
			"height": 51,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2B",
			"roundness": {
				"type": 3
			},
			"seed": 940578958,
			"version": 1,
			"versionNonce": 670076871,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "NQQBKR7Y"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "NQQBKR7Y",
			"type": "text",
			"x": 577.5,
			"y": 1047.5,
			"width": 231,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2C",
			"roundness": null,
			"seed": 1068155374,
			"version": 1,
			"versionNonce": 1573983137,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "← trạng thái ban đầu →",
			"rawText": "← trạng thái ban đầu →",
			"originalText": "← trạng thái ban đầu →",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "wzdp25B8",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "e0OeKVgw",
			"type": "rectangle",
			"x": 197,
			"y": 1130,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2D",
			"roundness": {
				"type": 3
			},
			"seed": 268671841,
			"version": 1,
			"versionNonce": 1712643115,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "caSMk7Ts"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "caSMk7Ts",
			"type": "text",
			"x": 237,
			"y": 1143,
			"width": 140,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2E",
			"roundness": null,
			"seed": 699715764,
			"version": 1,
			"versionNonce": 1486197076,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SYN_SENT",
			"rawText": "SYN_SENT",
			"originalText": "SYN_SENT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "e0OeKVgw",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "51Ownz81",
			"type": "arrow",
			"x": 307,
			"y": 1260,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2F",
			"roundness": null,
			"seed": 49412875,
			"version": 1,
			"versionNonce": 235533346,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "UG9NcZnl",
			"type": "text",
			"x": 589,
			"y": 1215,
			"width": 236,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2G",
			"roundness": null,
			"seed": 636898674,
			"version": 1,
			"versionNonce": 1495699811,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1. SYN, seq=1000",
			"rawText": "1. SYN, seq=1000",
			"originalText": "1. SYN, seq=1000",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "j8asb5OK",
			"type": "rectangle",
			"x": 553.5,
			"y": 1280,
			"width": 307,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2H",
			"roundness": {
				"type": 3
			},
			"seed": 97140253,
			"version": 1,
			"versionNonce": 329990401,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "n3A7mxUY"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "n3A7mxUY",
			"type": "text",
			"x": 565.5,
			"y": 1293,
			"width": 252,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2I",
			"roundness": null,
			"seed": 705851491,
			"version": 1,
			"versionNonce": 2000152799,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 1: client chứng minh\nmình gửi được",
			"rawText": "Bước 1: client chứng minh\nmình gửi được",
			"originalText": "Bước 1: client chứng minh\nmình gửi được",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "j8asb5OK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Id7MDb6q",
			"type": "rectangle",
			"x": 971.5,
			"y": 1300,
			"width": 271,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2J",
			"roundness": {
				"type": 3
			},
			"seed": 2124723874,
			"version": 1,
			"versionNonce": 2140330412,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Nztk0cOC"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Nztk0cOC",
			"type": "text",
			"x": 1000.5,
			"y": 1313,
			"width": 213,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2K",
			"roundness": null,
			"seed": 1451740063,
			"version": 1,
			"versionNonce": 234412479,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SYN_RECEIVED",
			"rawText": "SYN_RECEIVED",
			"originalText": "SYN_RECEIVED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Id7MDb6q",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "oZRz1cer",
			"type": "arrow",
			"x": 1107,
			"y": 1440,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2L",
			"roundness": null,
			"seed": 1959377440,
			"version": 1,
			"versionNonce": 778572032,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "sJyh9Mpy",
			"type": "text",
			"x": 486.5,
			"y": 1395,
			"width": 441,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2M",
			"roundness": null,
			"seed": 1696703415,
			"version": 1,
			"versionNonce": 1240548744,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2. SYN+ACK, seq=5000, ack=1001",
			"rawText": "2. SYN+ACK, seq=5000, ack=1001",
			"originalText": "2. SYN+ACK, seq=5000, ack=1001",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "pGL6E73j",
			"type": "rectangle",
			"x": 525.5,
			"y": 1460,
			"width": 363,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2N",
			"roundness": {
				"type": 3
			},
			"seed": 1453692888,
			"version": 1,
			"versionNonce": 396595731,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nTAw6p9r"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "nTAw6p9r",
			"type": "text",
			"x": 537.5,
			"y": 1473,
			"width": 302,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2O",
			"roundness": null,
			"seed": 1524649471,
			"version": 1,
			"versionNonce": 865875302,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 2: server chứng minh mình\nnhận được + gửi được",
			"rawText": "Bước 2: server chứng minh mình\nnhận được + gửi được",
			"originalText": "Bước 2: server chứng minh mình\nnhận được + gửi được",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "pGL6E73j",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "lBF6BuK4",
			"type": "rectangle",
			"x": 178,
			"y": 1480,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2P",
			"roundness": {
				"type": 3
			},
			"seed": 1406978148,
			"version": 1,
			"versionNonce": 1289186262,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "E8wx3D3s"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "E8wx3D3s",
			"type": "text",
			"x": 206.5,
			"y": 1493,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2Q",
			"roundness": null,
			"seed": 437849448,
			"version": 1,
			"versionNonce": 280695980,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "lBF6BuK4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "tFwyugC3",
			"type": "arrow",
			"x": 307,
			"y": 1620,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2R",
			"roundness": null,
			"seed": 1736804898,
			"version": 1,
			"versionNonce": 403684891,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "5AJMMOPK",
			"type": "text",
			"x": 589,
			"y": 1575,
			"width": 236,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2S",
			"roundness": null,
			"seed": 923875708,
			"version": 1,
			"versionNonce": 500202873,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3. ACK, ack=5001",
			"rawText": "3. ACK, ack=5001",
			"originalText": "3. ACK, ack=5001",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "kM57Be25",
			"type": "rectangle",
			"x": 553.5,
			"y": 1640,
			"width": 307,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2T",
			"roundness": {
				"type": 3
			},
			"seed": 1889996527,
			"version": 1,
			"versionNonce": 1609626288,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Z7tPT2HC"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Z7tPT2HC",
			"type": "text",
			"x": 565.5,
			"y": 1653,
			"width": 252,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2U",
			"roundness": null,
			"seed": 1840760525,
			"version": 1,
			"versionNonce": 2042524963,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 3: client chứng minh\nmình nhận được",
			"rawText": "Bước 3: client chứng minh\nmình nhận được",
			"originalText": "Bước 3: client chứng minh\nmình nhận được",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "kM57Be25",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Qm05gp0W",
			"type": "rectangle",
			"x": 978,
			"y": 1660,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2V",
			"roundness": {
				"type": 3
			},
			"seed": 260272793,
			"version": 1,
			"versionNonce": 1453950956,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DbYGwqgA"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "DbYGwqgA",
			"type": "text",
			"x": 1006.5,
			"y": 1673,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2W",
			"roundness": null,
			"seed": 1039063295,
			"version": 1,
			"versionNonce": 1846550949,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Qm05gp0W",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "q3ylgC7P",
			"type": "rectangle",
			"x": 157,
			"y": 1780,
			"width": 1100,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2X",
			"roundness": {
				"type": 3
			},
			"seed": 1735639044,
			"version": 1,
			"versionNonce": 801154735,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "t7ksmSqT"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "t7ksmSqT",
			"type": "text",
			"x": 501,
			"y": 1793,
			"width": 412,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"index": "b2Y",
			"roundness": null,
			"seed": 1180705907,
			"version": 1,
			"versionNonce": 1486985839,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bắt đầu gửi data (cả 2 chiều)",
			"rawText": "Bắt đầu gửi data (cả 2 chiều)",
			"originalText": "Bắt đầu gửi data (cả 2 chiều)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "q3ylgC7P",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "raZCMVen",
			"type": "rectangle",
			"x": 1737,
			"y": 927,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2Z",
			"roundness": {
				"type": 3
			},
			"seed": 1916944953,
			"version": 1,
			"versionNonce": 1762569621,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rz4AsU1S"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rz4AsU1S",
			"type": "text",
			"x": 1787,
			"y": 940,
			"width": 200,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2a",
			"roundness": null,
			"seed": 393628095,
			"version": 1,
			"versionNonce": 1813008826,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Process Client",
			"rawText": "Process Client",
			"originalText": "Process Client",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "raZCMVen",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "UZtHtnb0",
			"type": "rectangle",
			"x": 2357,
			"y": 927,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2b",
			"roundness": {
				"type": 3
			},
			"seed": 556251114,
			"version": 1,
			"versionNonce": 1832411970,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "U2niZJ6C"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "U2niZJ6C",
			"type": "text",
			"x": 2413.5,
			"y": 940,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2c",
			"roundness": null,
			"seed": 438169549,
			"version": 1,
			"versionNonce": 1063134785,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Kernel Client",
			"rawText": "Kernel Client",
			"originalText": "Kernel Client",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "UZtHtnb0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "dKTQDuH9",
			"type": "rectangle",
			"x": 3157,
			"y": 927,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2d",
			"roundness": {
				"type": 3
			},
			"seed": 1070242949,
			"version": 1,
			"versionNonce": 2005580524,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Zo0yA0lY"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Zo0yA0lY",
			"type": "text",
			"x": 3213.5,
			"y": 940,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2e",
			"roundness": null,
			"seed": 1953388050,
			"version": 1,
			"versionNonce": 1056178931,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Kernel Server",
			"rawText": "Kernel Server",
			"originalText": "Kernel Server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "dKTQDuH9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "IwGnshWo",
			"type": "rectangle",
			"x": 3757,
			"y": 927,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2f",
			"roundness": {
				"type": 3
			},
			"seed": 509502153,
			"version": 1,
			"versionNonce": 1403619378,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "6EDYNtw2"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "6EDYNtw2",
			"type": "text",
			"x": 3807,
			"y": 940,
			"width": 200,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2g",
			"roundness": null,
			"seed": 1754989814,
			"version": 1,
			"versionNonce": 803348591,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Process Server",
			"rawText": "Process Server",
			"originalText": "Process Server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "IwGnshWo",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "5mIPUDJw",
			"type": "rectangle",
			"x": 2547.5,
			"y": 1004,
			"width": 719,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2h",
			"roundness": {
				"type": 3
			},
			"seed": 335044040,
			"version": 1,
			"versionNonce": 392093377,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "15R7549L"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "15R7549L",
			"type": "text",
			"x": 2559.5,
			"y": 1017,
			"width": 620,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2i",
			"roundness": null,
			"seed": 1070005424,
			"version": 1,
			"versionNonce": 1060874288,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ô xanh = trạng thái TCP, thuộc về từng socket trong kernel.\nProcess không có trạng thái TCP — chỉ giữ fd trỏ tới socket.",
			"rawText": "Ô xanh = trạng thái TCP, thuộc về từng socket trong kernel.\nProcess không có trạng thái TCP — chỉ giữ fd trỏ tới socket.",
			"originalText": "Ô xanh = trạng thái TCP, thuộc về từng socket trong kernel.\nProcess không có trạng thái TCP — chỉ giữ fd trỏ tới socket.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "5mIPUDJw",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "EQOMrFLW",
			"type": "arrow",
			"x": 3907,
			"y": 1102,
			"width": 600,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2j",
			"roundness": null,
			"seed": 1019355147,
			"version": 1,
			"versionNonce": 301508102,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "UKVRDLPN",
			"type": "text",
			"x": 3383.5,
			"y": 1057,
			"width": 447,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2k",
			"roundness": null,
			"seed": 694788651,
			"version": 1,
			"versionNonce": 834223880,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "socket() → bind(:80) → listen()",
			"rawText": "socket() → bind(:80) → listen()",
			"originalText": "socket() → bind(:80) → listen()",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "iKUhsauv",
			"type": "rectangle",
			"x": 3197,
			"y": 1147,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2l",
			"roundness": {
				"type": 3
			},
			"seed": 2056873352,
			"version": 1,
			"versionNonce": 586131826,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ifHbjf49"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ifHbjf49",
			"type": "text",
			"x": 3252,
			"y": 1160,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2m",
			"roundness": null,
			"seed": 1725017304,
			"version": 1,
			"versionNonce": 1031039560,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "LISTEN",
			"rawText": "LISTEN",
			"originalText": "LISTEN",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "iKUhsauv",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "tkWsZUnx",
			"type": "rectangle",
			"x": 3059.5,
			"y": 1228,
			"width": 495,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2n",
			"roundness": {
				"type": 3
			},
			"seed": 1260249340,
			"version": 1,
			"versionNonce": 48532061,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rMRolmfE"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "rMRolmfE",
			"type": "text",
			"x": 3097,
			"y": 1241,
			"width": 420,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2o",
			"roundness": null,
			"seed": 1531963172,
			"version": 1,
			"versionNonce": 1274124592,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tạo SYN Queue + Accept Queue",
			"rawText": "tạo SYN Queue + Accept Queue",
			"originalText": "tạo SYN Queue + Accept Queue",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tkWsZUnx",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "zqFrV0es",
			"type": "rectangle",
			"x": 2542.5,
			"y": 1208,
			"width": 477,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2p",
			"roundness": {
				"type": 3
			},
			"seed": 2104906802,
			"version": 1,
			"versionNonce": 98894663,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bwkVgeQH"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "bwkVgeQH",
			"type": "text",
			"x": 2554.5,
			"y": 1221,
			"width": 404,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2q",
			"roundness": null,
			"seed": 2127228326,
			"version": 1,
			"versionNonce": 1196331628,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SYN Queue: đang bắt tay dở (SYN_RECV)\nAccept Queue: đã bắt tay xong,\nchờ process gọi accept()",
			"rawText": "SYN Queue: đang bắt tay dở (SYN_RECV)\nAccept Queue: đã bắt tay xong,\nchờ process gọi accept()",
			"originalText": "SYN Queue: đang bắt tay dở (SYN_RECV)\nAccept Queue: đã bắt tay xong,\nchờ process gọi accept()",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "zqFrV0es",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "MX3WhkMN",
			"type": "line",
			"x": 3019.5,
			"y": 1258.5,
			"width": 40,
			"height": 0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2r",
			"roundness": null,
			"seed": 854636384,
			"version": 1,
			"versionNonce": 1681839002,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "CkTI6Drb",
			"type": "arrow",
			"x": 3907,
			"y": 1372,
			"width": 600,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2s",
			"roundness": null,
			"seed": 1224888404,
			"version": 1,
			"versionNonce": 609181608,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "vNkQwse0",
			"type": "text",
			"x": 3554.5,
			"y": 1327,
			"width": 105,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2t",
			"roundness": null,
			"seed": 1741237609,
			"version": 1,
			"versionNonce": 215095564,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "accept()",
			"rawText": "accept()",
			"originalText": "accept()",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "PVRAcFMM",
			"type": "rectangle",
			"x": 3702,
			"y": 1417,
			"width": 410,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2u",
			"roundness": {
				"type": 3
			},
			"seed": 2099152637,
			"version": 1,
			"versionNonce": 366594789,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ims0D0Pa"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ims0D0Pa",
			"type": "text",
			"x": 3735,
			"y": 1430,
			"width": 344,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2v",
			"roundness": null,
			"seed": 1135102893,
			"version": 1,
			"versionNonce": 1541629787,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ngủ (block)\nchờ Accept Queue có hàng",
			"rawText": "ngủ (block)\nchờ Accept Queue có hàng",
			"originalText": "ngủ (block)\nchờ Accept Queue có hàng",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "PVRAcFMM",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "MDW7thrK",
			"type": "rectangle",
			"x": 3679,
			"y": 1535,
			"width": 456,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2w",
			"roundness": {
				"type": 3
			},
			"seed": 2069852526,
			"version": 1,
			"versionNonce": 2029237548,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Cn54Qfqt"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Cn54Qfqt",
			"type": "text",
			"x": 3691,
			"y": 1548,
			"width": 385,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2x",
			"roundness": null,
			"seed": 569866312,
			"version": 1,
			"versionNonce": 1662091582,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "accept() chỉ ngủ khi socket là blocking\nvà Accept Queue đang rỗng",
			"rawText": "accept() chỉ ngủ khi socket là blocking\nvà Accept Queue đang rỗng",
			"originalText": "accept() chỉ ngủ khi socket là blocking\nvà Accept Queue đang rỗng",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "MDW7thrK",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "cWGWOlFy",
			"type": "arrow",
			"x": 1887,
			"y": 1612,
			"width": 620,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2y",
			"roundness": null,
			"seed": 1250764876,
			"version": 1,
			"versionNonce": 1214306506,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					620,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "wo9gig8n",
			"type": "text",
			"x": 2017.5,
			"y": 1567,
			"width": 359,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b2z",
			"roundness": null,
			"seed": 80266070,
			"version": 1,
			"versionNonce": 1231648831,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "socket() → connect(IP:80)",
			"rawText": "socket() → connect(IP:80)",
			"originalText": "socket() → connect(IP:80)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "lmCRfgQU",
			"type": "rectangle",
			"x": 1774,
			"y": 1657,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b30",
			"roundness": {
				"type": 3
			},
			"seed": 28165654,
			"version": 1,
			"versionNonce": 918724152,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dK8lZsKE"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dK8lZsKE",
			"type": "text",
			"x": 1813,
			"y": 1670,
			"width": 148,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b31",
			"roundness": null,
			"seed": 264685603,
			"version": 1,
			"versionNonce": 1744505024,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ngủ (block)",
			"rawText": "ngủ (block)",
			"originalText": "ngủ (block)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "lmCRfgQU",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "uNDGRK3j",
			"type": "rectangle",
			"x": 2261,
			"y": 1657,
			"width": 492,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b32",
			"roundness": {
				"type": 3
			},
			"seed": 1071490824,
			"version": 1,
			"versionNonce": 204387828,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "35KMAZea"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "35KMAZea",
			"type": "text",
			"x": 2298.5,
			"y": 1670,
			"width": 417,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b33",
			"roundness": null,
			"seed": 111400479,
			"version": 1,
			"versionNonce": 1114028004,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "chọn ephemeral port (Src port)",
			"rawText": "chọn ephemeral port (Src port)",
			"originalText": "chọn ephemeral port (Src port)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "uNDGRK3j",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "5eSQkem6",
			"type": "rectangle",
			"x": 2397,
			"y": 1738,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b34",
			"roundness": {
				"type": 3
			},
			"seed": 391778428,
			"version": 1,
			"versionNonce": 1375890040,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "1K1U8cXy"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "1K1U8cXy",
			"type": "text",
			"x": 2437,
			"y": 1751,
			"width": 140,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b35",
			"roundness": null,
			"seed": 45206197,
			"version": 1,
			"versionNonce": 1073475499,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SYN_SENT",
			"rawText": "SYN_SENT",
			"originalText": "SYN_SENT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "5eSQkem6",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "dQaAPI5M",
			"type": "rectangle",
			"x": 1663,
			"y": 1740,
			"width": 448,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b36",
			"roundness": {
				"type": 3
			},
			"seed": 45567197,
			"version": 1,
			"versionNonce": 765040490,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jmKt2rKp"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jmKt2rKp",
			"type": "text",
			"x": 1675,
			"y": 1753,
			"width": 378,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b37",
			"roundness": null,
			"seed": 219877786,
			"version": 1,
			"versionNonce": 237072298,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Process chỉ gọi syscall rồi ngủ chờ —\ncả 3 bước ①②③ do 2 kernel tự làm",
			"rawText": "Process chỉ gọi syscall rồi ngủ chờ —\ncả 3 bước ①②③ do 2 kernel tự làm",
			"originalText": "Process chỉ gọi syscall rồi ngủ chờ —\ncả 3 bước ①②③ do 2 kernel tự làm",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "dQaAPI5M",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "qrHd3yPG",
			"type": "arrow",
			"x": 2507,
			"y": 1862,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b38",
			"roundness": null,
			"seed": 1183817937,
			"version": 1,
			"versionNonce": 787080396,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "0uHEo1Ik",
			"type": "text",
			"x": 2813.5,
			"y": 1817,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b39",
			"roundness": null,
			"seed": 2033107066,
			"version": 1,
			"versionNonce": 674543212,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① SYN, seq=x",
			"rawText": "① SYN, seq=x",
			"originalText": "① SYN, seq=x",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ZUKessvQ",
			"type": "rectangle",
			"x": 2999,
			"y": 1907,
			"width": 616,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3A",
			"roundness": {
				"type": 3
			},
			"seed": 48908675,
			"version": 1,
			"versionNonce": 1227313364,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "5GAsfeCe"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "5GAsfeCe",
			"type": "text",
			"x": 3043,
			"y": 1920,
			"width": 528,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3B",
			"roundness": null,
			"seed": 982912256,
			"version": 1,
			"versionNonce": 548058955,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tạo bản ghi tạm → cho vào SYN Queue",
			"rawText": "tạo bản ghi tạm → cho vào SYN Queue",
			"originalText": "tạo bản ghi tạm → cho vào SYN Queue",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZUKessvQ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "tPCxV91W",
			"type": "rectangle",
			"x": 3197,
			"y": 1988,
			"width": 220,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3C",
			"roundness": {
				"type": 3
			},
			"seed": 553538753,
			"version": 1,
			"versionNonce": 1026122853,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "MUBAzaXZ"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "MUBAzaXZ",
			"type": "text",
			"x": 3237,
			"y": 2001,
			"width": 140,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3D",
			"roundness": null,
			"seed": 506974519,
			"version": 1,
			"versionNonce": 1572448750,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "SYN_RECV",
			"rawText": "SYN_RECV",
			"originalText": "SYN_RECV",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "tPCxV91W",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "WkYJwRHS",
			"type": "arrow",
			"x": 3307,
			"y": 2112,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3E",
			"roundness": null,
			"seed": 1423768316,
			"version": 1,
			"versionNonce": 264306429,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "aoHGts7E",
			"type": "text",
			"x": 2719.5,
			"y": 2067,
			"width": 375,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3F",
			"roundness": null,
			"seed": 2020030481,
			"version": 1,
			"versionNonce": 844781952,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② SYN+ACK, seq=y, ack=x+1",
			"rawText": "② SYN+ACK, seq=y, ack=x+1",
			"originalText": "② SYN+ACK, seq=y, ack=x+1",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "yVeffSX0",
			"type": "rectangle",
			"x": 2378,
			"y": 2177,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3G",
			"roundness": {
				"type": 3
			},
			"seed": 336704144,
			"version": 1,
			"versionNonce": 729625508,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BnOtXd1s"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "BnOtXd1s",
			"type": "text",
			"x": 2406.5,
			"y": 2190,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3H",
			"roundness": null,
			"seed": 1180383209,
			"version": 1,
			"versionNonce": 597789299,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "yVeffSX0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "x1RGcXQ1",
			"type": "rectangle",
			"x": 2676,
			"y": 2144.5,
			"width": 422,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3I",
			"roundness": {
				"type": 3
			},
			"seed": 792095430,
			"version": 1,
			"versionNonce": 1153468428,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "z9NdT7l1"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "z9NdT7l1",
			"type": "text",
			"x": 2688,
			"y": 2157.5,
			"width": 355,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3J",
			"roundness": null,
			"seed": 518427005,
			"version": 1,
			"versionNonce": 525083103,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Client ESTABLISHED trước server\n(ngay khi nhận ②). Nếu ③ bị mất →\ngói data đầu tiên (mang cờ ACK)\nvẫn hoàn tất bắt tay.",
			"rawText": "Client ESTABLISHED trước server\n(ngay khi nhận ②). Nếu ③ bị mất →\ngói data đầu tiên (mang cờ ACK)\nvẫn hoàn tất bắt tay.",
			"originalText": "Client ESTABLISHED trước server\n(ngay khi nhận ②). Nếu ③ bị mất →\ngói data đầu tiên (mang cờ ACK)\nvẫn hoàn tất bắt tay.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "x1RGcXQ1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "v2T8Exbw",
			"type": "line",
			"x": 2636,
			"y": 2207.5,
			"width": 40,
			"height": 0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3K",
			"roundness": null,
			"seed": 606071293,
			"version": 1,
			"versionNonce": 349723046,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "qKmxkZwc",
			"type": "arrow",
			"x": 2507,
			"y": 2332,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3L",
			"roundness": null,
			"seed": 889187029,
			"version": 1,
			"versionNonce": 1428928182,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "PhPtQyD4",
			"type": "text",
			"x": 2800.5,
			"y": 2287,
			"width": 213,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3M",
			"roundness": null,
			"seed": 1202805354,
			"version": 1,
			"versionNonce": 177064048,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "③ ACK, ack=y+1",
			"rawText": "③ ACK, ack=y+1",
			"originalText": "③ ACK, ack=y+1",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "0RCmikN2",
			"type": "arrow",
			"x": 2507,
			"y": 2332,
			"width": 620,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3N",
			"roundness": null,
			"seed": 265235913,
			"version": 1,
			"versionNonce": 1081890942,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-620,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "G5cRojzM",
			"type": "text",
			"x": 2019.5,
			"y": 2287,
			"width": 355,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3O",
			"roundness": null,
			"seed": 1758349879,
			"version": 1,
			"versionNonce": 1532558674,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đánh thức → connect() OK",
			"rawText": "đánh thức → connect() OK",
			"originalText": "đánh thức → connect() OK",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "d0Cb1ntr",
			"type": "rectangle",
			"x": 1734,
			"y": 2377,
			"width": 306,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3P",
			"roundness": {
				"type": 3
			},
			"seed": 804037201,
			"version": 1,
			"versionNonce": 266416373,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "kL8qIgKX"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "kL8qIgKX",
			"type": "text",
			"x": 1777.5,
			"y": 2390,
			"width": 219,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3Q",
			"roundness": null,
			"seed": 1742313606,
			"version": 1,
			"versionNonce": 1252087608,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "write() gửi data",
			"rawText": "write() gửi data",
			"originalText": "write() gửi data",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "d0Cb1ntr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Araz2VJO",
			"type": "rectangle",
			"x": 3084,
			"y": 2377,
			"width": 446,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3R",
			"roundness": {
				"type": 3
			},
			"seed": 586650204,
			"version": 1,
			"versionNonce": 1359078875,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "XdVoaD2L"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "XdVoaD2L",
			"type": "text",
			"x": 3119,
			"y": 2390,
			"width": 376,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3S",
			"roundness": null,
			"seed": 1151692868,
			"version": 1,
			"versionNonce": 82831791,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "tạo Connected Socket\nSYN Queue → Accept Queue",
			"rawText": "tạo Connected Socket\nSYN Queue → Accept Queue",
			"originalText": "tạo Connected Socket\nSYN Queue → Accept Queue",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Araz2VJO",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "b9253aO9",
			"type": "rectangle",
			"x": 3178,
			"y": 2493,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3T",
			"roundness": {
				"type": 3
			},
			"seed": 1999060008,
			"version": 1,
			"versionNonce": 226784008,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "u26TlM1R"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "u26TlM1R",
			"type": "text",
			"x": 3206.5,
			"y": 2506,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3U",
			"roundness": null,
			"seed": 40884118,
			"version": 1,
			"versionNonce": 2018191293,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b9253aO9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "48LNwvAx",
			"type": "rectangle",
			"x": 2595,
			"y": 2362,
			"width": 449,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3V",
			"roundness": {
				"type": 3
			},
			"seed": 1248009053,
			"version": 1,
			"versionNonce": 933737265,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Ixup2K99"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Ixup2K99",
			"type": "text",
			"x": 2607,
			"y": 2375,
			"width": 379,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3W",
			"roundness": null,
			"seed": 601619015,
			"version": 1,
			"versionNonce": 2110547267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Connected Socket tạo ngay khi nhận ③,\nnằm sẵn trong Accept Queue.\naccept() chỉ lấy ra + cấp fd mới —\nchưa accept() vẫn ESTABLISHED.",
			"rawText": "Connected Socket tạo ngay khi nhận ③,\nnằm sẵn trong Accept Queue.\naccept() chỉ lấy ra + cấp fd mới —\nchưa accept() vẫn ESTABLISHED.",
			"originalText": "Connected Socket tạo ngay khi nhận ③,\nnằm sẵn trong Accept Queue.\naccept() chỉ lấy ra + cấp fd mới —\nchưa accept() vẫn ESTABLISHED.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "48LNwvAx",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "eeugBF4W",
			"type": "line",
			"x": 3044,
			"y": 2425,
			"width": 40,
			"height": 0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3X",
			"roundness": null,
			"seed": 2039405382,
			"version": 1,
			"versionNonce": 1001496536,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "iV0a9mBq",
			"type": "rectangle",
			"x": 2565,
			"y": 2512,
			"width": 479,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3Y",
			"roundness": {
				"type": 3
			},
			"seed": 864463311,
			"version": 1,
			"versionNonce": 551401608,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2nMKQG43"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "2nMKQG43",
			"type": "text",
			"x": 2577,
			"y": 2525,
			"width": 406,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3Z",
			"roundness": null,
			"seed": 228492571,
			"version": 1,
			"versionNonce": 527365058,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Xem trên Linux: ss -lnt → dòng LISTEN\nRecv-Q = số kết nối đang chờ accept()\nSend-Q = sức chứa Accept Queue",
			"rawText": "Xem trên Linux: ss -lnt → dòng LISTEN\nRecv-Q = số kết nối đang chờ accept()\nSend-Q = sức chứa Accept Queue",
			"originalText": "Xem trên Linux: ss -lnt → dòng LISTEN\nRecv-Q = số kết nối đang chờ accept()\nSend-Q = sức chứa Accept Queue",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "iV0a9mBq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "GDGgqong",
			"type": "line",
			"x": 3044,
			"y": 2562.5,
			"width": 134,
			"height": 39,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3a",
			"roundness": null,
			"seed": 826001986,
			"version": 1,
			"versionNonce": 1030686364,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					134,
					-39
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "dYXtK0JT",
			"type": "arrow",
			"x": 3307,
			"y": 2644,
			"width": 600,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3b",
			"roundness": null,
			"seed": 459747905,
			"version": 1,
			"versionNonce": 807034119,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "wxaNuPSr",
			"type": "text",
			"x": 3384.5,
			"y": 2599,
			"width": 445,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3c",
			"roundness": null,
			"seed": 559899578,
			"version": 1,
			"versionNonce": 1155863673,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đánh thức → accept() trả fd mới",
			"rawText": "đánh thức → accept() trả fd mới",
			"originalText": "đánh thức → accept() trả fd mới",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "OeNM4a1K",
			"type": "rectangle",
			"x": 3755,
			"y": 2689,
			"width": 304,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3d",
			"roundness": {
				"type": 3
			},
			"seed": 1101584756,
			"version": 1,
			"versionNonce": 1709995364,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CibyFN2K"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CibyFN2K",
			"type": "text",
			"x": 3782,
			"y": 2702,
			"width": 250,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3e",
			"roundness": null,
			"seed": 1663776780,
			"version": 1,
			"versionNonce": 1072772498,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đọc/ghi qua fd mới",
			"rawText": "đọc/ghi qua fd mới",
			"originalText": "đọc/ghi qua fd mới",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OeNM4a1K",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "aYo0OPqr",
			"type": "rectangle",
			"x": 3591,
			"y": 2772,
			"width": 632,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3f",
			"roundness": {
				"type": 3
			},
			"seed": 140603396,
			"version": 1,
			"versionNonce": 1500507317,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "E6seVsgD"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "E6seVsgD",
			"type": "text",
			"x": 3603,
			"y": 2785,
			"width": 542,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"index": "b3g",
			"roundness": null,
			"seed": 2056615025,
			"version": 1,
			"versionNonce": 238877669,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Listening Socket vẫn LISTEN ở :80 (đón client tiếp).\nConnected Socket dùng chung port 80 →\nkernel phân biệt bằng 5-tuple,\nserver không đổi sang port khác.",
			"rawText": "Listening Socket vẫn LISTEN ở :80 (đón client tiếp).\nConnected Socket dùng chung port 80 →\nkernel phân biệt bằng 5-tuple,\nserver không đổi sang port khác.",
			"originalText": "Listening Socket vẫn LISTEN ở :80 (đón client tiếp).\nConnected Socket dùng chung port 80 →\nkernel phân biệt bằng 5-tuple,\nserver không đổi sang port khác.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "aYo0OPqr",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "9p7kkHpn",
			"type": "rectangle",
			"x": 157,
			"y": 3287,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3h",
			"roundness": {
				"type": 3
			},
			"seed": 2129146341,
			"version": 1,
			"versionNonce": 1041269920,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "oEk4d9eJ"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "oEk4d9eJ",
			"type": "text",
			"x": 264.5,
			"y": 3300,
			"width": 85,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3i",
			"roundness": null,
			"seed": 316849022,
			"version": 1,
			"versionNonce": 1885836512,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Client",
			"rawText": "Client",
			"originalText": "Client",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "9p7kkHpn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "YoxCjf9l",
			"type": "rectangle",
			"x": 957,
			"y": 3287,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3j",
			"roundness": {
				"type": 3
			},
			"seed": 1175821291,
			"version": 1,
			"versionNonce": 1939218163,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3XZzWLAg"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3XZzWLAg",
			"type": "text",
			"x": 1064.5,
			"y": 3300,
			"width": 85,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3k",
			"roundness": null,
			"seed": 2033280122,
			"version": 1,
			"versionNonce": 1258044399,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Server",
			"rawText": "Server",
			"originalText": "Server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "YoxCjf9l",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "FrLX3XYa",
			"type": "rectangle",
			"x": 178,
			"y": 3390,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3l",
			"roundness": {
				"type": 3
			},
			"seed": 706380894,
			"version": 1,
			"versionNonce": 1556047235,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "tZ8ueA11"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "tZ8ueA11",
			"type": "text",
			"x": 206.5,
			"y": 3403,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3m",
			"roundness": null,
			"seed": 1059759230,
			"version": 1,
			"versionNonce": 228705465,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "FrLX3XYa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ih5zBiu6",
			"type": "rectangle",
			"x": 978,
			"y": 3390,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3n",
			"roundness": {
				"type": 3
			},
			"seed": 1522961796,
			"version": 1,
			"versionNonce": 666259467,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "TPxxHSD0"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "TPxxHSD0",
			"type": "text",
			"x": 1006.5,
			"y": 3403,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3o",
			"roundness": null,
			"seed": 667326874,
			"version": 1,
			"versionNonce": 1940245872,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ih5zBiu6",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "lRbkhhUE",
			"type": "rectangle",
			"x": 577.5,
			"y": 3394.5,
			"width": 259,
			"height": 51,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3p",
			"roundness": {
				"type": 3
			},
			"seed": 1094465988,
			"version": 1,
			"versionNonce": 386807231,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "olPGtccE"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "olPGtccE",
			"type": "text",
			"x": 589.5,
			"y": 3407.5,
			"width": 209,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3q",
			"roundness": null,
			"seed": 916428555,
			"version": 1,
			"versionNonce": 1196290546,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "← đang truyền data →",
			"rawText": "← đang truyền data →",
			"originalText": "← đang truyền data →",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "lRbkhhUE",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "SdqA1o7G",
			"type": "rectangle",
			"x": 194,
			"y": 3510,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3r",
			"roundness": {
				"type": 3
			},
			"seed": 808476553,
			"version": 1,
			"versionNonce": 1058140930,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qGkBIjSD"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qGkBIjSD",
			"type": "text",
			"x": 223.5,
			"y": 3523,
			"width": 167,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3s",
			"roundness": null,
			"seed": 1873224602,
			"version": 1,
			"versionNonce": 60646102,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FIN_WAIT_1",
			"rawText": "FIN_WAIT_1",
			"originalText": "FIN_WAIT_1",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "SdqA1o7G",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "iZZwNgoW",
			"type": "rectangle",
			"x": 460,
			"y": 3502.5,
			"width": 459,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3t",
			"roundness": {
				"type": 3
			},
			"seed": 508209607,
			"version": 1,
			"versionNonce": 141311090,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "I3ElNIhv"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "I3ElNIhv",
			"type": "text",
			"x": 472,
			"y": 3515.5,
			"width": 388,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3u",
			"roundness": null,
			"seed": 75647558,
			"version": 1,
			"versionNonce": 1946706724,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Ví dụ client đóng trước (active close).\nBên nào đóng trước cũng được.",
			"rawText": "Ví dụ client đóng trước (active close).\nBên nào đóng trước cũng được.",
			"originalText": "Ví dụ client đóng trước (active close).\nBên nào đóng trước cũng được.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "iZZwNgoW",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "EgA4KpIP",
			"type": "line",
			"x": 420,
			"y": 3540.5,
			"width": 40,
			"height": 0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3v",
			"roundness": null,
			"seed": 717757514,
			"version": 1,
			"versionNonce": 240121207,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "HvgmQq88",
			"type": "arrow",
			"x": 307,
			"y": 3658,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3w",
			"roundness": null,
			"seed": 1790162647,
			"version": 1,
			"versionNonce": 188611130,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "PqKmeNwI",
			"type": "text",
			"x": 589,
			"y": 3613,
			"width": 236,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3x",
			"roundness": null,
			"seed": 1852678452,
			"version": 1,
			"versionNonce": 927928723,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "1. FIN, seq=2000",
			"rawText": "1. FIN, seq=2000",
			"originalText": "1. FIN, seq=2000",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ABpPkQww",
			"type": "rectangle",
			"x": 524,
			"y": 3678,
			"width": 366,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3y",
			"roundness": {
				"type": 3
			},
			"seed": 1104200578,
			"version": 1,
			"versionNonce": 876608812,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "dLkIzCO0"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "dLkIzCO0",
			"type": "text",
			"x": 536,
			"y": 3691,
			"width": 305,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b3z",
			"roundness": null,
			"seed": 765295543,
			"version": 1,
			"versionNonce": 460679610,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 1: client hết data để gửi\n→ đóng chiều Client → Server",
			"rawText": "Bước 1: client hết data để gửi\n→ đóng chiều Client → Server",
			"originalText": "Bước 1: client hết data để gửi\n→ đóng chiều Client → Server",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ABpPkQww",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "pS7vEwTz",
			"type": "rectangle",
			"x": 991.5,
			"y": 3774,
			"width": 231,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b40",
			"roundness": {
				"type": 3
			},
			"seed": 735452885,
			"version": 1,
			"versionNonce": 1357588004,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "t6rUrGsK"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "t6rUrGsK",
			"type": "text",
			"x": 1018.5,
			"y": 3787,
			"width": 177,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b41",
			"roundness": null,
			"seed": 399232946,
			"version": 1,
			"versionNonce": 1364332199,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSE_WAIT",
			"rawText": "CLOSE_WAIT",
			"originalText": "CLOSE_WAIT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "pS7vEwTz",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "xlpkXV9I",
			"type": "arrow",
			"x": 1107,
			"y": 3898,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b42",
			"roundness": null,
			"seed": 239374790,
			"version": 1,
			"versionNonce": 30075195,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "yxkt6GXA",
			"type": "text",
			"x": 589,
			"y": 3853,
			"width": 236,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b43",
			"roundness": null,
			"seed": 258384511,
			"version": 1,
			"versionNonce": 1555191975,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "2. ACK, ack=2001",
			"rawText": "2. ACK, ack=2001",
			"originalText": "2. ACK, ack=2001",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "AJbfNw5I",
			"type": "rectangle",
			"x": 495.5,
			"y": 3918,
			"width": 423,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b44",
			"roundness": {
				"type": 3
			},
			"seed": 1183470147,
			"version": 1,
			"versionNonce": 1433650181,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mpaPdVRy"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mpaPdVRy",
			"type": "text",
			"x": 507.5,
			"y": 3931,
			"width": 356,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b45",
			"roundness": null,
			"seed": 634714332,
			"version": 1,
			"versionNonce": 1137199900,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 2: server xác nhận FIN. Chiều\nServer → Client vẫn mở: server vẫn\ngửi tiếp data được (half-close)",
			"rawText": "Bước 2: server xác nhận FIN. Chiều\nServer → Client vẫn mở: server vẫn\ngửi tiếp data được (half-close)",
			"originalText": "Bước 2: server xác nhận FIN. Chiều\nServer → Client vẫn mở: server vẫn\ngửi tiếp data được (half-close)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "AJbfNw5I",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "t3b25yLM",
			"type": "rectangle",
			"x": 194,
			"y": 4053,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b46",
			"roundness": {
				"type": 3
			},
			"seed": 1223650446,
			"version": 1,
			"versionNonce": 1891199042,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "HQVB19r2"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "HQVB19r2",
			"type": "text",
			"x": 223.5,
			"y": 4066,
			"width": 167,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b47",
			"roundness": null,
			"seed": 703395333,
			"version": 1,
			"versionNonce": 743030505,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FIN_WAIT_2",
			"rawText": "FIN_WAIT_2",
			"originalText": "FIN_WAIT_2",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "t3b25yLM",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "LTll03Xq",
			"type": "rectangle",
			"x": 474.5,
			"y": 4048,
			"width": 545,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b48",
			"roundness": {
				"type": 3
			},
			"seed": 1298924631,
			"version": 1,
			"versionNonce": 1631783159,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "p8z3XRRU"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "p8z3XRRU",
			"type": "text",
			"x": 486.5,
			"y": 4061,
			"width": 465,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b49",
			"roundness": null,
			"seed": 972647784,
			"version": 1,
			"versionNonce": 1007897945,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Vì sao đóng cần 4 bước? Bước 2 và 3 tách nhau\nvì server có thể còn data. Không còn gì thì\nserver gộp 2 + 3 thành 1 gói FIN+ACK.",
			"rawText": "Vì sao đóng cần 4 bước? Bước 2 và 3 tách nhau\nvì server có thể còn data. Không còn gì thì\nserver gộp 2 + 3 thành 1 gói FIN+ACK.",
			"originalText": "Vì sao đóng cần 4 bước? Bước 2 và 3 tách nhau\nvì server có thể còn data. Không còn gì thì\nserver gộp 2 + 3 thành 1 gói FIN+ACK.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "LTll03Xq",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "JYzCjMYu",
			"type": "arrow",
			"x": 1107,
			"y": 4228,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4A",
			"roundness": null,
			"seed": 111131307,
			"version": 1,
			"versionNonce": 1885382957,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "QqHs4TfM",
			"type": "text",
			"x": 560.5,
			"y": 4183,
			"width": 293,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4B",
			"roundness": null,
			"seed": 1381998358,
			"version": 1,
			"versionNonce": 983228387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "data còn lại (nếu có)",
			"rawText": "data còn lại (nếu có)",
			"originalText": "data còn lại (nếu có)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "FYyJnpGC",
			"type": "rectangle",
			"x": 994,
			"y": 4273,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4C",
			"roundness": {
				"type": 3
			},
			"seed": 1770815682,
			"version": 1,
			"versionNonce": 1079119961,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "UqEncVOE"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "UqEncVOE",
			"type": "text",
			"x": 1037,
			"y": 4286,
			"width": 140,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4D",
			"roundness": null,
			"seed": 131436712,
			"version": 1,
			"versionNonce": 681473201,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "LAST_ACK",
			"rawText": "LAST_ACK",
			"originalText": "LAST_ACK",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "FYyJnpGC",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ikZ4A6nC",
			"type": "rectangle",
			"x": 677,
			"y": 4278,
			"width": 277,
			"height": 51,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4E",
			"roundness": {
				"type": 3
			},
			"seed": 266773173,
			"version": 1,
			"versionNonce": 1517071776,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DF2UXLtK"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "DF2UXLtK",
			"type": "text",
			"x": 689,
			"y": 4291,
			"width": 225,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4F",
			"roundness": null,
			"seed": 454085024,
			"version": 1,
			"versionNonce": 1225508495,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "server cũng gọi close()",
			"rawText": "server cũng gọi close()",
			"originalText": "server cũng gọi close()",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "ikZ4A6nC",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "2tN9AFNg",
			"type": "line",
			"x": 954,
			"y": 4303.5,
			"width": 40,
			"height": 0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4G",
			"roundness": null,
			"seed": 2016035405,
			"version": 1,
			"versionNonce": 1805804706,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "dtWbhJRe",
			"type": "arrow",
			"x": 1107,
			"y": 4398,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4H",
			"roundness": null,
			"seed": 899140701,
			"version": 1,
			"versionNonce": 384119609,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "qzt3x9yu",
			"type": "text",
			"x": 589,
			"y": 4353,
			"width": 236,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4I",
			"roundness": null,
			"seed": 1504328131,
			"version": 1,
			"versionNonce": 1097759886,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "3. FIN, seq=7000",
			"rawText": "3. FIN, seq=7000",
			"originalText": "3. FIN, seq=7000",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "FcEcnfCB",
			"type": "rectangle",
			"x": 524.5,
			"y": 4418,
			"width": 365,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4J",
			"roundness": {
				"type": 3
			},
			"seed": 2037489919,
			"version": 1,
			"versionNonce": 1052818827,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "M0OuRJXi"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "M0OuRJXi",
			"type": "text",
			"x": 536.5,
			"y": 4431,
			"width": 304,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4K",
			"roundness": null,
			"seed": 1017542551,
			"version": 1,
			"versionNonce": 819062679,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 3: server hết data\n→ đóng chiều Server → Client",
			"rawText": "Bước 3: server hết data\n→ đóng chiều Server → Client",
			"originalText": "Bước 3: server hết data\n→ đóng chiều Server → Client",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "FcEcnfCB",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "jhBz63RU",
			"type": "rectangle",
			"x": 194,
			"y": 4514,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4L",
			"roundness": {
				"type": 3
			},
			"seed": 1680078552,
			"version": 1,
			"versionNonce": 1065314528,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Wo1HKIxv"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Wo1HKIxv",
			"type": "text",
			"x": 227.5,
			"y": 4527,
			"width": 159,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4M",
			"roundness": null,
			"seed": 1518547130,
			"version": 1,
			"versionNonce": 146453607,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TIME_WAIT",
			"rawText": "TIME_WAIT",
			"originalText": "TIME_WAIT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jhBz63RU",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "2kCB9E29",
			"type": "arrow",
			"x": 307,
			"y": 4638,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4N",
			"roundness": null,
			"seed": 2069389269,
			"version": 1,
			"versionNonce": 1351835307,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "GUTZJlZ5",
			"type": "text",
			"x": 589,
			"y": 4593,
			"width": 236,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4O",
			"roundness": null,
			"seed": 2092155004,
			"version": 1,
			"versionNonce": 203889932,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "4. ACK, ack=7001",
			"rawText": "4. ACK, ack=7001",
			"originalText": "4. ACK, ack=7001",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "sCWT4xpf",
			"type": "rectangle",
			"x": 474,
			"y": 4658,
			"width": 466,
			"height": 51,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4P",
			"roundness": {
				"type": 3
			},
			"seed": 1727824864,
			"version": 1,
			"versionNonce": 1542220795,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "yRYIR5FU"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "yRYIR5FU",
			"type": "text",
			"x": 486,
			"y": 4671,
			"width": 394,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4Q",
			"roundness": null,
			"seed": 1455584238,
			"version": 1,
			"versionNonce": 880723601,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bước 4: client xác nhận FIN của server",
			"rawText": "Bước 4: client xác nhận FIN của server",
			"originalText": "Bước 4: client xác nhận FIN của server",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "sCWT4xpf",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "9TeegJXe",
			"type": "rectangle",
			"x": 994,
			"y": 4729,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4R",
			"roundness": {
				"type": 3
			},
			"seed": 1176447634,
			"version": 1,
			"versionNonce": 2016382978,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "s13x0sI9"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "s13x0sI9",
			"type": "text",
			"x": 1052,
			"y": 4742,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4S",
			"roundness": null,
			"seed": 644721808,
			"version": 1,
			"versionNonce": 275565457,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSED",
			"rawText": "CLOSED",
			"originalText": "CLOSED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "9TeegJXe",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "795sGTj3",
			"type": "rectangle",
			"x": 171,
			"y": 4729,
			"width": 272,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4T",
			"roundness": {
				"type": 3
			},
			"seed": 491266382,
			"version": 1,
			"versionNonce": 1550487911,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "u1AFj5hS"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "u1AFj5hS",
			"type": "text",
			"x": 196.5,
			"y": 4742,
			"width": 221,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4U",
			"roundness": null,
			"seed": 2045240887,
			"version": 1,
			"versionNonce": 2096761414,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "chờ 2×MSL (60s)",
			"rawText": "chờ 2×MSL (60s)",
			"originalText": "chờ 2×MSL (60s)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "795sGTj3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "8Qn9mOYJ",
			"type": "rectangle",
			"x": 483,
			"y": 4729,
			"width": 460,
			"height": 151,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4V",
			"roundness": {
				"type": 3
			},
			"seed": 1173631179,
			"version": 1,
			"versionNonce": 1058303696,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "99aNLHnP"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "99aNLHnP",
			"type": "text",
			"x": 495,
			"y": 4742,
			"width": 389,
			"height": 125,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4W",
			"roundness": null,
			"seed": 1305390336,
			"version": 1,
			"versionNonce": 1143887660,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chỉ bên đóng trước mới có TIME_WAIT.\nChờ 2×MSL (Linux: 60s) để:\n• gửi lại ACK bước 4 nếu nó bị mất\n• gói cũ lạc đường không lẫn vào\n  kết nối mới cùng 5-tuple",
			"rawText": "Chỉ bên đóng trước mới có TIME_WAIT.\nChờ 2×MSL (Linux: 60s) để:\n• gửi lại ACK bước 4 nếu nó bị mất\n• gói cũ lạc đường không lẫn vào\n  kết nối mới cùng 5-tuple",
			"originalText": "Chỉ bên đóng trước mới có TIME_WAIT.\nChờ 2×MSL (Linux: 60s) để:\n• gửi lại ACK bước 4 nếu nó bị mất\n• gói cũ lạc đường không lẫn vào\n  kết nối mới cùng 5-tuple",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "8Qn9mOYJ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "5RqQqsXr",
			"type": "line",
			"x": 443,
			"y": 4759.5,
			"width": 40,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4X",
			"roundness": null,
			"seed": 1836674358,
			"version": 1,
			"versionNonce": 443490397,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					45
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "8V4v2wMU",
			"type": "rectangle",
			"x": 194,
			"y": 4900,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4Y",
			"roundness": {
				"type": 3
			},
			"seed": 1169102831,
			"version": 1,
			"versionNonce": 1157725268,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4jZRJDPw"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4jZRJDPw",
			"type": "text",
			"x": 252,
			"y": 4913,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"fhIlqAkW"
			],
			"frameId": null,
			"index": "b4Z",
			"roundness": null,
			"seed": 977055875,
			"version": 1,
			"versionNonce": 1542939914,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSED",
			"rawText": "CLOSED",
			"originalText": "CLOSED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8V4v2wMU",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "OS2K1CT7",
			"type": "rectangle",
			"x": 1737,
			"y": 3287,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4a",
			"roundness": {
				"type": 3
			},
			"seed": 1362829061,
			"version": 1,
			"versionNonce": 636147740,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CQGUya7w"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "CQGUya7w",
			"type": "text",
			"x": 1787,
			"y": 3300,
			"width": 200,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4b",
			"roundness": null,
			"seed": 1927568345,
			"version": 1,
			"versionNonce": 1803797755,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Process Client",
			"rawText": "Process Client",
			"originalText": "Process Client",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "OS2K1CT7",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "deYT6NAy",
			"type": "rectangle",
			"x": 2357,
			"y": 3287,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4c",
			"roundness": {
				"type": 3
			},
			"seed": 185382362,
			"version": 1,
			"versionNonce": 2133427238,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "KATgwo5q"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "KATgwo5q",
			"type": "text",
			"x": 2413.5,
			"y": 3300,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4d",
			"roundness": null,
			"seed": 1155017686,
			"version": 1,
			"versionNonce": 1144264368,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Kernel Client",
			"rawText": "Kernel Client",
			"originalText": "Kernel Client",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "deYT6NAy",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "TDJjFHXE",
			"type": "rectangle",
			"x": 3157,
			"y": 3287,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4e",
			"roundness": {
				"type": 3
			},
			"seed": 63556426,
			"version": 1,
			"versionNonce": 1817508557,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "3fJ4jdlG"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "3fJ4jdlG",
			"type": "text",
			"x": 3213.5,
			"y": 3300,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4f",
			"roundness": null,
			"seed": 420704436,
			"version": 1,
			"versionNonce": 2124104403,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Kernel Server",
			"rawText": "Kernel Server",
			"originalText": "Kernel Server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "TDJjFHXE",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "mURew82e",
			"type": "rectangle",
			"x": 3757,
			"y": 3287,
			"width": 300,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4g",
			"roundness": {
				"type": 3
			},
			"seed": 704216270,
			"version": 1,
			"versionNonce": 281686543,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RCOj64a4"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RCOj64a4",
			"type": "text",
			"x": 3807,
			"y": 3300,
			"width": 200,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4h",
			"roundness": null,
			"seed": 697558743,
			"version": 1,
			"versionNonce": 417316744,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Process Server",
			"rawText": "Process Server",
			"originalText": "Process Server",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "mURew82e",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "JriTvtbA",
			"type": "rectangle",
			"x": 2378,
			"y": 3390,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4i",
			"roundness": {
				"type": 3
			},
			"seed": 1599587022,
			"version": 1,
			"versionNonce": 1488097295,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4XeDwpQS"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4XeDwpQS",
			"type": "text",
			"x": 2406.5,
			"y": 3403,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4j",
			"roundness": null,
			"seed": 476785001,
			"version": 1,
			"versionNonce": 1083820401,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "JriTvtbA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "0O47E9R9",
			"type": "rectangle",
			"x": 3178,
			"y": 3390,
			"width": 258,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4k",
			"roundness": {
				"type": 3
			},
			"seed": 1579028234,
			"version": 1,
			"versionNonce": 873075754,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PPhn0iXy"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "PPhn0iXy",
			"type": "text",
			"x": 3206.5,
			"y": 3403,
			"width": 201,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4l",
			"roundness": null,
			"seed": 560398320,
			"version": 1,
			"versionNonce": 291597488,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ESTABLISHED",
			"rawText": "ESTABLISHED",
			"originalText": "ESTABLISHED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "0O47E9R9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ucDLfDyp",
			"type": "rectangle",
			"x": 3772,
			"y": 3390,
			"width": 270,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4m",
			"roundness": {
				"type": 3
			},
			"seed": 477798724,
			"version": 1,
			"versionNonce": 1615480405,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OvQKzJKS"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "OvQKzJKS",
			"type": "text",
			"x": 3797.5,
			"y": 3403,
			"width": 219,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4n",
			"roundness": null,
			"seed": 1810860471,
			"version": 1,
			"versionNonce": 2117493345,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "ngủ trong read()\nchờ data",
			"rawText": "ngủ trong read()\nchờ data",
			"originalText": "ngủ trong read()\nchờ data",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ucDLfDyp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "1RsZArye",
			"type": "arrow",
			"x": 1887,
			"y": 3578,
			"width": 620,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4o",
			"roundness": null,
			"seed": 507375507,
			"version": 1,
			"versionNonce": 275224673,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					620,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "nQjbtwma",
			"type": "text",
			"x": 2138,
			"y": 3533,
			"width": 118,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4p",
			"roundness": null,
			"seed": 1355352659,
			"version": 1,
			"versionNonce": 822432175,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "close(fd)",
			"rawText": "close(fd)",
			"originalText": "close(fd)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "wCqlcVV0",
			"type": "rectangle",
			"x": 1694,
			"y": 3623,
			"width": 386,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4q",
			"roundness": {
				"type": 3
			},
			"seed": 928312046,
			"version": 1,
			"versionNonce": 1547299855,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "oNOAV5sC"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "oNOAV5sC",
			"type": "text",
			"x": 1725.5,
			"y": 3636,
			"width": 323,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4r",
			"roundness": null,
			"seed": 766153704,
			"version": 1,
			"versionNonce": 1947660217,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "close() trả về ngay\n→ làm việc khác / exit",
			"rawText": "close() trả về ngay\n→ làm việc khác / exit",
			"originalText": "close() trả về ngay\n→ làm việc khác / exit",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "wCqlcVV0",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "e4yp6Td3",
			"type": "rectangle",
			"x": 1728.5,
			"y": 3741,
			"width": 317,
			"height": 76,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4s",
			"roundness": {
				"type": 3
			},
			"seed": 1608985891,
			"version": 1,
			"versionNonce": 24153689,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "epBqAhlD"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "epBqAhlD",
			"type": "text",
			"x": 1740.5,
			"y": 3754,
			"width": 261,
			"height": 50,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4t",
			"roundness": null,
			"seed": 1790917955,
			"version": 1,
			"versionNonce": 1050677159,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Process không chờ ①–④:\nphần đóng do kernel tự làm",
			"rawText": "Process không chờ ①–④:\nphần đóng do kernel tự làm",
			"originalText": "Process không chờ ①–④:\nphần đóng do kernel tự làm",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "e4yp6Td3",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "EcOUKUMe",
			"type": "rectangle",
			"x": 2260.5,
			"y": 3623,
			"width": 493,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4u",
			"roundness": {
				"type": 3
			},
			"seed": 1437602791,
			"version": 1,
			"versionNonce": 1908886583,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jlY5IPfT"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jlY5IPfT",
			"type": "text",
			"x": 2298,
			"y": 3636,
			"width": 418,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4v",
			"roundness": null,
			"seed": 698353792,
			"version": 1,
			"versionNonce": 1232867219,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "gửi nốt data trong send buffer\n→ gửi FIN",
			"rawText": "gửi nốt data trong send buffer\n→ gửi FIN",
			"originalText": "gửi nốt data trong send buffer\n→ gửi FIN",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "EcOUKUMe",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "L0tUlwIc",
			"type": "rectangle",
			"x": 2394,
			"y": 3739,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4w",
			"roundness": {
				"type": 3
			},
			"seed": 1145790938,
			"version": 1,
			"versionNonce": 2043643912,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Z1OMS8kL"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Z1OMS8kL",
			"type": "text",
			"x": 2423.5,
			"y": 3752,
			"width": 167,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4x",
			"roundness": null,
			"seed": 1074478650,
			"version": 1,
			"versionNonce": 299624588,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FIN_WAIT_1",
			"rawText": "FIN_WAIT_1",
			"originalText": "FIN_WAIT_1",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "L0tUlwIc",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "uK9B3qKa",
			"type": "arrow",
			"x": 2507,
			"y": 3863,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4y",
			"roundness": null,
			"seed": 1043044155,
			"version": 1,
			"versionNonce": 1208565120,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "uHpa7Y6f",
			"type": "text",
			"x": 2813.5,
			"y": 3818,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b4z",
			"roundness": null,
			"seed": 991325958,
			"version": 1,
			"versionNonce": 775245224,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "① FIN, seq=u",
			"rawText": "① FIN, seq=u",
			"originalText": "① FIN, seq=u",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ZwntV4E1",
			"type": "rectangle",
			"x": 3053.5,
			"y": 3908,
			"width": 507,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b50",
			"roundness": {
				"type": 3
			},
			"seed": 1220601951,
			"version": 1,
			"versionNonce": 705094937,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "9khO0Pu0"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "9khO0Pu0",
			"type": "text",
			"x": 3091.5,
			"y": 3921,
			"width": 431,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b51",
			"roundness": null,
			"seed": 1491174570,
			"version": 1,
			"versionNonce": 524989269,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đánh dấu EOF (client hết data)\n→ gửi ACK",
			"rawText": "đánh dấu EOF (client hết data)\n→ gửi ACK",
			"originalText": "đánh dấu EOF (client hết data)\n→ gửi ACK",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ZwntV4E1",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "8UB4X5fp",
			"type": "rectangle",
			"x": 3191.5,
			"y": 4024,
			"width": 231,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b52",
			"roundness": {
				"type": 3
			},
			"seed": 1462953348,
			"version": 1,
			"versionNonce": 1739254219,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "SXF64jFQ"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "SXF64jFQ",
			"type": "text",
			"x": 3218.5,
			"y": 4037,
			"width": 177,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b53",
			"roundness": null,
			"seed": 1603778025,
			"version": 1,
			"versionNonce": 1646229304,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSE_WAIT",
			"rawText": "CLOSE_WAIT",
			"originalText": "CLOSE_WAIT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "8UB4X5fp",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "JAuzapEA",
			"type": "arrow",
			"x": 3307,
			"y": 4148,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b54",
			"roundness": null,
			"seed": 288401713,
			"version": 1,
			"versionNonce": 580899,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "aN8sw7xd",
			"type": "text",
			"x": 2800.5,
			"y": 4103,
			"width": 213,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b55",
			"roundness": null,
			"seed": 1161812031,
			"version": 1,
			"versionNonce": 1744230460,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "② ACK, ack=u+1",
			"rawText": "② ACK, ack=u+1",
			"originalText": "② ACK, ack=u+1",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "z0ssHsdG",
			"type": "arrow",
			"x": 3307,
			"y": 4148,
			"width": 600,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b56",
			"roundness": null,
			"seed": 719081524,
			"version": 1,
			"versionNonce": 1334528979,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "TlkQkC1A",
			"type": "text",
			"x": 3432.5,
			"y": 4103,
			"width": 349,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b57",
			"roundness": null,
			"seed": 437229800,
			"version": 1,
			"versionNonce": 383348760,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "đánh thức → read() trả 0",
			"rawText": "đánh thức → read() trả 0",
			"originalText": "đánh thức → read() trả 0",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ASrK3uTs",
			"type": "rectangle",
			"x": 2394,
			"y": 4193,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b58",
			"roundness": {
				"type": 3
			},
			"seed": 995409553,
			"version": 1,
			"versionNonce": 4693953,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "E5vIf43P"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "E5vIf43P",
			"type": "text",
			"x": 2423.5,
			"y": 4206,
			"width": 167,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b59",
			"roundness": null,
			"seed": 550478054,
			"version": 1,
			"versionNonce": 1931795686,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "FIN_WAIT_2",
			"rawText": "FIN_WAIT_2",
			"originalText": "FIN_WAIT_2",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ASrK3uTs",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "EDCOIGK4",
			"type": "rectangle",
			"x": 2660,
			"y": 4173,
			"width": 453,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5A",
			"roundness": {
				"type": 3
			},
			"seed": 1732097293,
			"version": 1,
			"versionNonce": 1099005860,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Lbmkrg80"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Lbmkrg80",
			"type": "text",
			"x": 2672,
			"y": 4186,
			"width": 383,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5B",
			"roundness": null,
			"seed": 880560457,
			"version": 1,
			"versionNonce": 722050791,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chờ FIN của server. Socket đã close()\nthì kernel chỉ chờ tối đa\ntcp_fin_timeout (mặc định 60s)",
			"rawText": "Chờ FIN của server. Socket đã close()\nthì kernel chỉ chờ tối đa\ntcp_fin_timeout (mặc định 60s)",
			"originalText": "Chờ FIN của server. Socket đã close()\nthì kernel chỉ chờ tối đa\ntcp_fin_timeout (mặc định 60s)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "EDCOIGK4",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "dHAvlRa1",
			"type": "line",
			"x": 2620,
			"y": 4223.5,
			"width": 40,
			"height": 0,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5C",
			"roundness": null,
			"seed": 2052326980,
			"version": 1,
			"versionNonce": 720162684,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "BFzOTlU9",
			"type": "rectangle",
			"x": 3636,
			"y": 4193,
			"width": 542,
			"height": 96,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5D",
			"roundness": {
				"type": 3
			},
			"seed": 309429128,
			"version": 1,
			"versionNonce": 860497341,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "qkMI41Hy"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "qkMI41Hy",
			"type": "text",
			"x": 3676,
			"y": 4206,
			"width": 462,
			"height": 70,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5E",
			"roundness": null,
			"seed": 457520583,
			"version": 1,
			"versionNonce": 1656567842,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "read() = 0 → biết client đã đóng\nxử lý nốt, vẫn write() được",
			"rawText": "read() = 0 → biết client đã đóng\nxử lý nốt, vẫn write() được",
			"originalText": "read() = 0 → biết client đã đóng\nxử lý nốt, vẫn write() được",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "BFzOTlU9",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "DiHDNjLv",
			"type": "rectangle",
			"x": 3677.5,
			"y": 4311,
			"width": 459,
			"height": 101,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5F",
			"roundness": {
				"type": 3
			},
			"seed": 1650128155,
			"version": 1,
			"versionNonce": 1579031958,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "RnIMHjCZ"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "RnIMHjCZ",
			"type": "text",
			"x": 3689.5,
			"y": 4324,
			"width": 388,
			"height": 75,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5G",
			"roundness": null,
			"seed": 648856877,
			"version": 1,
			"versionNonce": 830181957,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Server ở CLOSE_WAIT tới khi process\ngọi close(). Quên close() → socket kẹt\nCLOSE_WAIT mãi (lỗi leak fd hay gặp)",
			"rawText": "Server ở CLOSE_WAIT tới khi process\ngọi close(). Quên close() → socket kẹt\nCLOSE_WAIT mãi (lỗi leak fd hay gặp)",
			"originalText": "Server ở CLOSE_WAIT tới khi process\ngọi close(). Quên close() → socket kẹt\nCLOSE_WAIT mãi (lỗi leak fd hay gặp)",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "DiHDNjLv",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "NsJuTrUi",
			"type": "arrow",
			"x": 3907,
			"y": 4518,
			"width": 600,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5H",
			"roundness": null,
			"seed": 1617719327,
			"version": 1,
			"versionNonce": 1873733267,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-600,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "u7jCG7fg",
			"type": "text",
			"x": 3548,
			"y": 4473,
			"width": 118,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5I",
			"roundness": null,
			"seed": 538003268,
			"version": 1,
			"versionNonce": 163178964,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "close(fd)",
			"rawText": "close(fd)",
			"originalText": "close(fd)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "zF2H8oms",
			"type": "rectangle",
			"x": 3194,
			"y": 4563,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5J",
			"roundness": {
				"type": 3
			},
			"seed": 706663292,
			"version": 1,
			"versionNonce": 1988823823,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "reNEdF8n"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "reNEdF8n",
			"type": "text",
			"x": 3251,
			"y": 4576,
			"width": 112,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5K",
			"roundness": null,
			"seed": 2012403380,
			"version": 1,
			"versionNonce": 51424843,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "gửi FIN",
			"rawText": "gửi FIN",
			"originalText": "gửi FIN",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "zF2H8oms",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "bpGFdoKa",
			"type": "rectangle",
			"x": 3194,
			"y": 4644,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5L",
			"roundness": {
				"type": 3
			},
			"seed": 487913850,
			"version": 1,
			"versionNonce": 431882084,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0efg5Yl0"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0efg5Yl0",
			"type": "text",
			"x": 3237,
			"y": 4657,
			"width": 140,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5M",
			"roundness": null,
			"seed": 978786352,
			"version": 1,
			"versionNonce": 1532290330,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "LAST_ACK",
			"rawText": "LAST_ACK",
			"originalText": "LAST_ACK",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "bpGFdoKa",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "i3pbbutS",
			"type": "arrow",
			"x": 3307,
			"y": 4768,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5N",
			"roundness": null,
			"seed": 1754623014,
			"version": 1,
			"versionNonce": 192903563,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "OE1tir1F",
			"type": "text",
			"x": 2813.5,
			"y": 4723,
			"width": 187,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5O",
			"roundness": null,
			"seed": 2001512227,
			"version": 1,
			"versionNonce": 1289081441,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "③ FIN, seq=w",
			"rawText": "③ FIN, seq=w",
			"originalText": "③ FIN, seq=w",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "EapmfF06",
			"type": "rectangle",
			"x": 2394,
			"y": 4813,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5P",
			"roundness": {
				"type": 3
			},
			"seed": 1513704593,
			"version": 1,
			"versionNonce": 550999815,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "FtzLvX1o"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "FtzLvX1o",
			"type": "text",
			"x": 2427.5,
			"y": 4826,
			"width": 159,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5Q",
			"roundness": null,
			"seed": 1141507835,
			"version": 1,
			"versionNonce": 1010283352,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "TIME_WAIT",
			"rawText": "TIME_WAIT",
			"originalText": "TIME_WAIT",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "EapmfF06",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "VH9PwKe6",
			"type": "arrow",
			"x": 2507,
			"y": 4938,
			"width": 800,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5R",
			"roundness": null,
			"seed": 1202671363,
			"version": 1,
			"versionNonce": 2057916043,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					800,
					0
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "RtFyM5dp",
			"type": "text",
			"x": 2800.5,
			"y": 4893,
			"width": 213,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5S",
			"roundness": null,
			"seed": 2109764905,
			"version": 1,
			"versionNonce": 1192578526,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "④ ACK, ack=w+1",
			"rawText": "④ ACK, ack=w+1",
			"originalText": "④ ACK, ack=w+1",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Dc06UTB2",
			"type": "rectangle",
			"x": 3163.5,
			"y": 4983,
			"width": 287,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5T",
			"roundness": {
				"type": 3
			},
			"seed": 1654060319,
			"version": 1,
			"versionNonce": 1351306939,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BmSWxTgP"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "BmSWxTgP",
			"type": "text",
			"x": 3190,
			"y": 4996,
			"width": 234,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5U",
			"roundness": null,
			"seed": 1739601928,
			"version": 1,
			"versionNonce": 1897319532,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "giải phóng socket",
			"rawText": "giải phóng socket",
			"originalText": "giải phóng socket",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Dc06UTB2",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "cy1pxSn2",
			"type": "rectangle",
			"x": 3194,
			"y": 5064,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5V",
			"roundness": {
				"type": 3
			},
			"seed": 1299790296,
			"version": 1,
			"versionNonce": 823423768,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0qRgcwHF"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "0qRgcwHF",
			"type": "text",
			"x": 3252,
			"y": 5077,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5W",
			"roundness": null,
			"seed": 1888660203,
			"version": 1,
			"versionNonce": 1906867989,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSED",
			"rawText": "CLOSED",
			"originalText": "CLOSED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "cy1pxSn2",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "4OraO9ie",
			"type": "rectangle",
			"x": 2316.5,
			"y": 4983,
			"width": 381,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5X",
			"roundness": {
				"type": 3
			},
			"seed": 248884207,
			"version": 1,
			"versionNonce": 1208132080,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Zj2JZc8u"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Zj2JZc8u",
			"type": "text",
			"x": 2348,
			"y": 4996,
			"width": 318,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5Y",
			"roundness": null,
			"seed": 2023349687,
			"version": 1,
			"versionNonce": 653978371,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "giữ socket 2×MSL (60s)",
			"rawText": "giữ socket 2×MSL (60s)",
			"originalText": "giữ socket 2×MSL (60s)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "4OraO9ie",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "FX23l33k",
			"type": "rectangle",
			"x": 2737.5,
			"y": 4978,
			"width": 353,
			"height": 126,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5Z",
			"roundness": {
				"type": 3
			},
			"seed": 1956372119,
			"version": 1,
			"versionNonce": 1847743661,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "aFH1jURw"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "aFH1jURw",
			"type": "text",
			"x": 2749.5,
			"y": 4991,
			"width": 293,
			"height": 100,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5a",
			"roundness": null,
			"seed": 1592671036,
			"version": 1,
			"versionNonce": 752818722,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Socket TIME_WAIT không còn\nprocess nào giữ — ss -tanp\nthấy cột Process trống.\nHết 60s kernel tự giải phóng.",
			"rawText": "Socket TIME_WAIT không còn\nprocess nào giữ — ss -tanp\nthấy cột Process trống.\nHết 60s kernel tự giải phóng.",
			"originalText": "Socket TIME_WAIT không còn\nprocess nào giữ — ss -tanp\nthấy cột Process trống.\nHết 60s kernel tự giải phóng.",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "FX23l33k",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "7DOvczpD",
			"type": "line",
			"x": 2697.5,
			"y": 5013.5,
			"width": 40,
			"height": 27.5,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5b",
			"roundness": null,
			"seed": 1332439354,
			"version": 1,
			"versionNonce": 2016535648,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					40,
					27.5
				]
			],
			"startBinding": null,
			"endBinding": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"moveMidPointsWithElement": false,
			"polygon": false
		},
		{
			"id": "DrUEjYpt",
			"type": "rectangle",
			"x": 2394,
			"y": 5124,
			"width": 226,
			"height": 61,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5c",
			"roundness": {
				"type": 3
			},
			"seed": 1762234818,
			"version": 1,
			"versionNonce": 1207431142,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "jJmT6rok"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "jJmT6rok",
			"type": "text",
			"x": 2452,
			"y": 5137,
			"width": 110,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"LsakxcMw"
			],
			"frameId": null,
			"index": "b5d",
			"roundness": null,
			"seed": 908140893,
			"version": 1,
			"versionNonce": 1408665948,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "CLOSED",
			"rawText": "CLOSED",
			"originalText": "CLOSED",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "DrUEjYpt",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "T2i9viwB",
			"type": "rectangle",
			"x": 426,
			"y": 728,
			"width": 562,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5e",
			"roundness": {
				"type": 3
			},
			"seed": 1085474369,
			"version": 1,
			"versionNonce": 963399668,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mmHgxoDt"
				},
				{
					"id": "ICC9TpLm",
					"type": "arrow"
				},
				{
					"id": "OXCwDeB7",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mmHgxoDt",
			"type": "text",
			"x": 483,
			"y": 741,
			"width": 448,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5f",
			"roundness": null,
			"seed": 1236993057,
			"version": 1,
			"versionNonce": 1523971227,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bắt tay 3 bước (3-way handshake)",
			"rawText": "Bắt tay 3 bước (3-way handshake)",
			"originalText": "Bắt tay 3 bước (3-way handshake)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "T2i9viwB",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "idLf5ccZ",
			"type": "rectangle",
			"x": 2490,
			"y": 728,
			"width": 874,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5g",
			"roundness": {
				"type": 3
			},
			"seed": 1569690279,
			"version": 1,
			"versionNonce": 193728454,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "wAerWWyV"
				},
				{
					"id": "FqRQ4yEP",
					"type": "arrow"
				},
				{
					"id": "OXCwDeB7",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "wAerWWyV",
			"type": "text",
			"x": 2564,
			"y": 741,
			"width": 726,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5h",
			"roundness": null,
			"seed": 1708444748,
			"version": 1,
			"versionNonce": 731685579,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Bắt tay 3 bước — góc nhìn Kernel / Process (Linux)",
			"rawText": "Bắt tay 3 bước — góc nhìn Kernel / Process (Linux)",
			"originalText": "Bắt tay 3 bước — góc nhìn Kernel / Process (Linux)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "idLf5ccZ",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "6Ou1x0ah",
			"type": "rectangle",
			"x": 416.5,
			"y": 3088,
			"width": 581,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5i",
			"roundness": {
				"type": 3
			},
			"seed": 426687700,
			"version": 1,
			"versionNonce": 1032865728,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DTqgo2pf"
				},
				{
					"id": "DUAPGn2u",
					"type": "arrow"
				},
				{
					"id": "tT9UpEDC",
					"type": "arrow"
				},
				{
					"id": "9LeqMd8l",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "DTqgo2pf",
			"type": "text",
			"x": 474.5,
			"y": 3101,
			"width": 465,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5j",
			"roundness": null,
			"seed": 1422485378,
			"version": 1,
			"versionNonce": 1222692793,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đóng kết nối 4 bước (4-way close)",
			"rawText": "Đóng kết nối 4 bước (4-way close)",
			"originalText": "Đóng kết nối 4 bước (4-way close)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6Ou1x0ah",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "CshtPUXA",
			"type": "rectangle",
			"x": 2515,
			"y": 3088,
			"width": 824,
			"height": 61,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5k",
			"roundness": {
				"type": 3
			},
			"seed": 874267145,
			"version": 1,
			"versionNonce": 1876190900,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "7MGCwJgv"
				},
				{
					"id": "clnSkIJn",
					"type": "arrow"
				},
				{
					"id": "tT9UpEDC",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "7MGCwJgv",
			"type": "text",
			"x": 2586,
			"y": 3101,
			"width": 682,
			"height": 35,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b5l",
			"roundness": null,
			"seed": 199645778,
			"version": 1,
			"versionNonce": 1797014274,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Đóng 4 bước — góc nhìn Kernel / Process (Linux)",
			"rawText": "Đóng 4 bước — góc nhìn Kernel / Process (Linux)",
			"originalText": "Đóng 4 bước — góc nhìn Kernel / Process (Linux)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "CshtPUXA",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "cC8yFrKP",
			"type": "text",
			"x": 3424,
			"y": 748,
			"width": 101,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5m",
			"roundness": null,
			"seed": 171827325,
			"version": 1,
			"versionNonce": 206943052,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chú thích:",
			"rawText": "Chú thích:",
			"originalText": "Chú thích:",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "UoaI5lZe",
			"type": "rectangle",
			"x": 3549,
			"y": 736,
			"width": 136,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5n",
			"roundness": {
				"type": 3
			},
			"seed": 998507616,
			"version": 1,
			"versionNonce": 1396547502,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Rzzcbs69"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "Rzzcbs69",
			"type": "text",
			"x": 3571,
			"y": 746,
			"width": 92,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5o",
			"roundness": null,
			"seed": 711329094,
			"version": 1,
			"versionNonce": 1531725599,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Hành động",
			"rawText": "Hành động",
			"originalText": "Hành động",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "UoaI5lZe",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "jGgt7vPb",
			"type": "rectangle",
			"x": 3701,
			"y": 736,
			"width": 204,
			"height": 45,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5p",
			"roundness": {
				"type": 3
			},
			"seed": 1286603478,
			"version": 1,
			"versionNonce": 2036411675,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "mG0CWU5d"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "mG0CWU5d",
			"type": "text",
			"x": 3726.5,
			"y": 746,
			"width": 153,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5q",
			"roundness": null,
			"seed": 1468403005,
			"version": 1,
			"versionNonce": 395677433,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Trạng thái TCP",
			"rawText": "Trạng thái TCP",
			"originalText": "Trạng thái TCP",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "jGgt7vPb",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "jJCQ8gnn",
			"type": "rectangle",
			"x": 3921,
			"y": 736,
			"width": 147,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5r",
			"roundness": {
				"type": 3
			},
			"seed": 12439558,
			"version": 1,
			"versionNonce": 1762543479,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "DsAkKI3u"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "DsAkKI3u",
			"type": "text",
			"x": 3933,
			"y": 746,
			"width": 102,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"Y0ljElMf"
			],
			"frameId": null,
			"index": "b5s",
			"roundness": null,
			"seed": 1302525628,
			"version": 1,
			"versionNonce": 1983016886,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giải thích",
			"rawText": "Giải thích",
			"originalText": "Giải thích",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "jJCQ8gnn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "XbrYyM89",
			"type": "text",
			"x": 3399,
			"y": 3108,
			"width": 101,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5t",
			"roundness": null,
			"seed": 1315864532,
			"version": 1,
			"versionNonce": 816457862,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Chú thích:",
			"rawText": "Chú thích:",
			"originalText": "Chú thích:",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "Uo6Q4eFh",
			"type": "rectangle",
			"x": 3524,
			"y": 3096,
			"width": 136,
			"height": 45,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5u",
			"roundness": {
				"type": 3
			},
			"seed": 1704186456,
			"version": 1,
			"versionNonce": 1207613135,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ANtcpYCn"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "ANtcpYCn",
			"type": "text",
			"x": 3546,
			"y": 3106,
			"width": 92,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5v",
			"roundness": null,
			"seed": 876028864,
			"version": 1,
			"versionNonce": 459789818,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Hành động",
			"rawText": "Hành động",
			"originalText": "Hành động",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "Uo6Q4eFh",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "T8Y5hDSn",
			"type": "rectangle",
			"x": 3676,
			"y": 3096,
			"width": 204,
			"height": 45,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5w",
			"roundness": {
				"type": 3
			},
			"seed": 1259736697,
			"version": 1,
			"versionNonce": 1938346706,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "eq8Yti2K"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "eq8Yti2K",
			"type": "text",
			"x": 3701.5,
			"y": 3106,
			"width": 153,
			"height": 25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5x",
			"roundness": null,
			"seed": 838456725,
			"version": 1,
			"versionNonce": 1255222495,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Trạng thái TCP",
			"rawText": "Trạng thái TCP",
			"originalText": "Trạng thái TCP",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "T8Y5hDSn",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "tLOdjgu8",
			"type": "rectangle",
			"x": 3896,
			"y": 3096,
			"width": 147,
			"height": 45,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "#f1f3f5",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5y",
			"roundness": {
				"type": 3
			},
			"seed": 422238325,
			"version": 1,
			"versionNonce": 2026252091,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4aGMZpxi"
				}
			],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false
		},
		{
			"id": "4aGMZpxi",
			"type": "text",
			"x": 3908,
			"y": 3106,
			"width": 102,
			"height": 25,
			"angle": 0,
			"strokeColor": "#495057",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [
				"qTmzCuAv"
			],
			"frameId": null,
			"index": "b5z",
			"roundness": null,
			"seed": 1835823775,
			"version": 1,
			"versionNonce": 1966724030,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"text": "Giải thích",
			"rawText": "Giải thích",
			"originalText": "Giải thích",
			"fontSize": 20,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "tLOdjgu8",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null
		},
		{
			"id": "ICC9TpLm",
			"type": "arrow",
			"x": 707.0562,
			"y": 789,
			"width": 0.08379999999999654,
			"height": 99,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b60",
			"roundness": {
				"type": 2
			},
			"seed": 126473600,
			"version": 1,
			"versionNonce": 1986584387,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.08379999999999654,
					99
				]
			],
			"startBinding": {
				"elementId": "T2i9viwB",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "AFcoACpP",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "FqRQ4yEP",
			"type": "arrow",
			"x": 2927.0874,
			"y": 789,
			"width": 0.176600000000235,
			"height": 99,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b61",
			"roundness": {
				"type": 2
			},
			"seed": 888449080,
			"version": 1,
			"versionNonce": 1840328432,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.176600000000235,
					99
				]
			],
			"startBinding": {
				"elementId": "idLf5ccZ",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "4Mp5FTot",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "DUAPGn2u",
			"type": "arrow",
			"x": 707.0581,
			"y": 3149,
			"width": 0.08190000000001874,
			"height": 99,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b62",
			"roundness": {
				"type": 2
			},
			"seed": 1789717173,
			"version": 1,
			"versionNonce": 1295064304,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.08190000000001874,
					99
				]
			],
			"startBinding": {
				"elementId": "6Ou1x0ah",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "UETFqS8q",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "clnSkIJn",
			"type": "arrow",
			"x": 2927.0824000000002,
			"y": 3149,
			"width": 0.1815999999998894,
			"height": 99,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b63",
			"roundness": {
				"type": 2
			},
			"seed": 763981786,
			"version": 1,
			"versionNonce": 2053486347,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					0.1815999999998894,
					99
				]
			],
			"startBinding": {
				"elementId": "CshtPUXA",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "1aiCLZz9",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "OXCwDeB7",
			"type": "arrow",
			"x": 988,
			"y": 758.5061,
			"width": 1502,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b64",
			"roundness": {
				"type": 2
			},
			"seed": 855362454,
			"version": 1,
			"versionNonce": 241880974,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					1502,
					0
				]
			],
			"startBinding": {
				"elementId": "T2i9viwB",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "idLf5ccZ",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "tT9UpEDC",
			"type": "arrow",
			"x": 997.5,
			"y": 3118.5061,
			"width": 1517.5,
			"height": 0,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b65",
			"roundness": {
				"type": 2
			},
			"seed": 1632750278,
			"version": 1,
			"versionNonce": 1410132067,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					1517.5,
					0
				]
			],
			"startBinding": {
				"elementId": "6Ou1x0ah",
				"mode": "orbit",
				"fixedPoint": [
					1,
					0.5001
				]
			},
			"endBinding": {
				"elementId": "CshtPUXA",
				"mode": "orbit",
				"fixedPoint": [
					0,
					0.5001
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "9LeqMd8l",
			"type": "arrow",
			"x": 707.14,
			"y": 1888,
			"width": 0.08190000000001874,
			"height": 1200,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b66",
			"roundness": {
				"type": 2
			},
			"seed": 195047287,
			"version": 1,
			"versionNonce": 1738400835,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795366172156,
			"created": 1795366172156,
			"link": null,
			"locked": false,
			"hasTextLink": false,
			"points": [
				[
					0,
					0
				],
				[
					-0.08190000000001874,
					1200
				]
			],
			"startBinding": {
				"elementId": "AFcoACpP",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "6Ou1x0ah",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false
		},
		{
			"id": "VR9ubusu",
			"type": "rectangle",
			"x": -423,
			"y": 412,
			"width": 702,
			"height": 166,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"strokeStyle": "solid",
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ptgUzEjf"
				},
				{
					"id": "nB6nhddd",
					"type": "arrow"
				}
			],
			"updated": 1795500000000,
			"link": null,
			"locked": false,
			"backgroundColor": "#ffec99",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"roughness": 0,
			"seed": 656741838,
			"versionNonce": 1762773470,
			"version": 1,
			"index": "b67",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "ptgUzEjf",
			"type": "text",
			"x": -418,
			"y": 425,
			"width": 544.0245971679688,
			"height": 140,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b68",
			"roundness": null,
			"seed": 285680178,
			"version": 2,
			"versionNonce": 1616320587,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342999,
			"created": 1795273172760,
			"locked": false,
			"text": "Server side: 1 server kết nối nhiều client\n-> Mọi client vào cùng 1 port (vd 443)\n-> Server phân biệt client bằng\nIP + Src port của client (5-tuple)",
			"rawText": "Server side: 1 server kết nối nhiều client\n-> Mọi client vào cùng 1 port (vd 443)\n-> Server phân biệt client bằng\nIP + Src port của client (5-tuple)",
			"fontSize": 28,
			"baseFontSize": null,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "VR9ubusu",
			"originalText": "Server side: 1 server kết nối nhiều client\n-> Mọi client vào cùng 1 port (vd 443)\n-> Server phân biệt client bằng\nIP + Src port của client (5-tuple)",
			"autoResize": true,
			"lineHeight": 1.25,
			"labelPosition": null,
			"hasTextLink": false,
			"link": null
		},
		{
			"id": "nB6nhddd",
			"type": "arrow",
			"x": -411.3869345454545,
			"y": 308,
			"width": 321.5050745454547,
			"height": 98.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "b69",
			"roundness": {
				"type": 2
			},
			"seed": 724433294,
			"version": 2,
			"versionNonce": 1592344427,
			"isDeleted": false,
			"boundElements": [],
			"updated": 1795277342973,
			"created": 1795273957203,
			"link": null,
			"locked": false,
			"points": [
				[
					0,
					0
				],
				[
					321.5050745454547,
					98.5
				]
			],
			"startBinding": {
				"elementId": "6sKT4t2W",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					1
				]
			},
			"endBinding": {
				"elementId": "VR9ubusu",
				"mode": "orbit",
				"fixedPoint": [
					0.5001,
					0
				]
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false,
			"moveMidPointsWithElement": false,
			"hasTextLink": false
		},
		{
			"id": "AFcoACpP",
			"type": "rectangle",
			"x": 7,
			"y": 888,
			"width": 1400,
			"height": 1000,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"McIFLpuch1HsXAPmEmpC"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"id": "vfGfQJJR",
					"type": "arrow"
				},
				{
					"id": "ICC9TpLm",
					"type": "arrow"
				},
				{
					"id": "9LeqMd8l",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"link": null,
			"locked": false,
			"seed": 1837545614,
			"versionNonce": 1107366033,
			"version": 2,
			"index": "b6A",
			"created": null,
			"hasTextLink": false
		},
		{
			"id": "4Mp5FTot",
			"type": "rectangle",
			"x": 1607,
			"y": 888,
			"width": 2640,
			"height": 2060,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 0,
			"opacity": 100,
			"groupIds": [
				"W79hlPER4VoNY1Qt27Sz"
			],
			"frameId": null,
			"roundness": {
				"type": 3
			},
			"isDeleted": false,
			"boundElements": [
				{
					"id": "FqRQ4yEP",
					"type": "arrow"
				}
			],
			"updated": 1795366172156,
			"link": null,
			"locked": false,
			"seed": 1578903914,
			"versionNonce": 1162973687,
			"version": 3,
			"index": "b6B",
			"created": null,
			"hasTextLink": false
		}
	],
	"appState": {
		"theme": "light",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemBackgroundColor": "transparent",
		"currentItemFillStyle": "solid",
		"currentItemStickynoteStrokeColor": "#1e1e1e",
		"currentItemStrokeWidthKey": "medium",
		"currentItemStrokeVariability": "constant",
		"currentItemStrokeStyle": "solid",
		"currentItemRoughness": 1,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 5,
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"currentItemArrowType": "round",
		"currentItemFrameRole": null,
		"scrollX": 263.09555249674304,
		"scrollY": -731.9854821826623,
		"zoom": {
			"value": 0.534247
		},
		"currentItemRoundness": "round",
		"gridSize": 20,
		"gridStep": 5,
		"gridModeEnabled": false,
		"gridColor": {
			"Bold": "rgba(179, 179, 179, 0.5)",
			"Regular": "rgba(204, 204, 204, 0.5)"
		},
		"colorTopPicks": {
			"elementStroke": null,
			"elementBackground": null,
			"bucketFill": null,
			"stickyNoteStroke": null,
			"stickyNoteBackground": null
		},
		"fontTopPicks": null,
		"currentStrokeOptions": null,
		"frameRendering": {
			"enabled": true,
			"clip": true,
			"name": true,
			"outline": true,
			"markerName": true,
			"markerEnabled": true
		},
		"objectsSnapModeEnabled": false,
		"activeTool": {
			"type": "selection",
			"customType": null,
			"locked": false,
			"fromSelection": false,
			"lastActiveTool": null
		},
		"disableContextMenu": false,
		"bindingPreference": "enabled",
		"isMidpointSnappingEnabled": true,
		"boxSelectionMode": "contain",
		"inputDevice": "auto"
	},
	"files": {}
}
```
%%