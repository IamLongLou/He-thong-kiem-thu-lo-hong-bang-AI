<a id="worker-filesystem-policy-landlock"></a>
# Chính sách hệ thống tệp của worker (Landlock)

> Việc thực thi trên Docker và Kubernetes cần [#1394](https://github.com/BaaRai/ARTEX/pull/1394).
> Các yêu cầu tác vụ, bản ghi phê duyệt và API quản lý cũng cần
> [#1506](https://github.com/BaaRai/ARTEX/pull/1506).
> [Báo cáo tình trạng](#runner-health) phân biệt chế độ đã cấu hình, khả năng
> của máy chủ và chính sách cơ sở.

Kho mã nguồn được sao chép, SDK hoặc tập lệnh cài đặt có thể chạy mã mà tác tử chưa từng viết.
Khi Landlock hoạt động, nhân hệ điều hành giới hạn các thao tác hệ thống tệp của
các lệnh worker và tiến trình con của chúng, kể cả sau khi tiến trình cha kết thúc.
[Chế độ](#modes) quyết định cách xử lý nếu không thể áp dụng chính sách.

> Đầu vào bên ngoài có thể ảnh hưởng đến quá trình tính toán, nhưng không được
> mặc nhiên nhận thêm quyền.

<a id="how-the-feature-is-built"></a>
## Cách xây dựng tính năng

Tích hợp worker và báo cáo tình trạng có chung ba điều kiện tiên quyết.

1. [#1393](https://github.com/BaaRai/ARTEX/pull/1393) định nghĩa mô hình chính sách
   (`Policy`, `Access`, `Rule`) và danh sách cho phép của worker (`WorkerPolicy`).
   Bảng kiểm thử ghi lại các quyền dự kiến cho từng đường dẫn.
2. [#1395](https://github.com/BaaRai/ARTEX/pull/1395) xử lý việc thực thi ở cấp nhân
   (`Restrict`, `ABI`), quyền theo từng ABI và kiểm thử hồi quy của nhân.
3. [#1396](https://github.com/BaaRai/ARTEX/pull/1396) đóng gói wrapper worker
   (`artex-exec-wrap`) cùng thông báo, kiểm thử và quy trình đóng gói image.

Sau #1396, có thể tích hợp hai thay đổi sau theo thứ tự bất kỳ.

- [#1394](https://github.com/BaaRai/ARTEX/pull/1394) bao gồm cấu hình runner,
  Docker và Kubernetes, chẩn đoán, Helm và Compose.
- [#1398](https://github.com/BaaRai/ARTEX/pull/1398) bổ sung hướng dẫn này và báo cáo
  chế độ đã cấu hình, ABI của runner cùng các quyền cơ sở trong [tình trạng runner](#runner-health).

Phần tích hợp panel trong [#1506](https://github.com/BaaRai/ARTEX/pull/1506)
phụ thuộc vào #1394. Phần này bổ sung bản ghi phê duyệt tác vụ, migration và API.

<a id="what-is-enforced"></a>
## Những gì được thực thi

Bảng mô tả các quyền do `landlock.WorkerPolicy()` cấp khi việc thực thi thành công.
Các tiến trình con kế thừa những giới hạn này. Quyền tệp và tùy chọn mount có thể
tiếp tục giới hạn quyền truy cập.

Landlock áp dụng quy tắc cho [cấu trúc phân cấp tệp](https://docs.kernel.org/userspace-api/landlock.html#bind-mounts-and-overlayfs).
Nó không kiểm tra runner có đăng ký một mount hay không. Bind mount có thể
để lộ dữ liệu trong cấu trúc phân cấp được cho phép. Không đưa dữ liệu panel,
thông tin xác thực và workspace của tác vụ khác vào các mount của worker.

| Đường dẫn | Đọc | Ghi | Thực thi |
|---|---|---|---|
| `/workspace`, `/home/exec` | có | có | có |
| `/tmp` | có | có | không (worker Docker cũng mount đường dẫn này với `noexec`; `emptyDir` của Kubernetes thì không, vì vậy chính sách mới giữ cho nó không thể thực thi tại đó) |
| `/usr`, `/bin`, `/sbin`, `/lib`, `/lib32`, `/lib64`, `/libx32`, `/opt` | có | không | có |
| `/mnt/extra` (chỉ các bind bổ sung do người vận hành cấu hình) | có | không | có |
| `/app/skills` (các Skill đi kèm image) | có | không | có |
| `/etc`, `/proc`, `/sys`, `/dev`, `/run`, `/var` | có | không | không |
| `/usr/local/lib/artex-pycache` | có | có (các thư mục con tmpfs của pycache) | kế thừa từ `/usr`, nên trên thực tế là có: Docker mount các thư mục con với `noexec`, còn `emptyDir` của Kubernetes thì không |
| `/dev/null`, `/dev/zero`, `/dev/full`, `/dev/random`, `/dev/urandom`, `/dev/tty`, `/dev/ptmx`, `/dev/pts`, `/dev/kvm` | có | có | — |

Trong bố cục worker tiêu chuẩn, chính sách không cấp quyền truy cập `/data`, `/root`
hoặc các phần của `/app` nằm ngoài `/app/skills`. Quyền đọc trên `/dev` cũng bao gồm
`/dev/shm`. Chỉ các đường dẫn thiết bị được liệt kê mới có quyền ghi.

Quyền được cộng dồn theo cấu trúc phân cấp. Bộ nhớ đệm Python kế thừa quyền thực thi
từ `/usr`, ngoài các quyền đọc và ghi được cấp rõ ràng. Tùy chọn mount `noexec` của
Docker vẫn áp dụng cho các thư mục con của bộ nhớ đệm. Bind bổ sung chỉ đọc vẫn giữ
quyền thực thi theo chính sách, tùy thuộc vào mount và quyền của tệp.

Chính sách này được cố định trong mã và lệnh không thể mở rộng nó qua argv hoặc
`Env` của exec: bộ xác thực yêu cầu exec từ chối các tên `ARTEX_*`, còn chế độ
chính sách là cờ dòng lệnh do runner quản lý, không phải biến mà lệnh có thể đặt.

<a id="fail-and-retry"></a>
## Thất bại rồi thử lại

Ý tưởng cốt lõi là **thất bại rồi thử lại**. Khi nhân từ chối quyền truy cập, bên gọi
có thể sửa một lỗi hợp lệ, chẳng hạn chọn thư mục có quyền ghi, rồi thử lại trong
cùng chính sách. Lặp lại thao tác bị từ chối không cấp thêm quyền cho bên gọi.
Muốn cấp quyền rộng hơn phải có quyết định phê duyệt riêng.
[Quy trình phê duyệt tác vụ](#task-requests-and-approvals) cần #1506.

Chính sách mạng trong tương lai có thể dùng nguyên tắc tương tự để giảm rủi ro
kết nối đi ra đáng ngờ. Thay đổi này không bổ sung kiểm soát mạng hoặc tự động thử lại.

**Chẩn đoán runner (cần #1394).** Gợi ý khi lệnh thất bại liệt kê các thư mục làm việc
phổ biến và lược bỏ một số quyền được cấp. Xem [bảng quyền](#what-is-enforced) để biết
về bind bổ sung chỉ đọc, Skill đi kèm và các quyền được kế thừa.

Chỉ riêng lỗi quyền không đủ để kết luận Landlock gây ra lỗi. Runner không hiển thị
gợi ý nếu wrapper báo rằng chính sách không khả dụng.

Một trường hợp bị từ chối không biểu hiện như lỗi quyền. Trên ABI 1 (Linux 5.13 đến 5.18),
nhân không có quyền `REFER`, vì vậy việc di chuyển hoặc tạo hard link cho tệp **giữa hai
thư mục** sẽ thất bại với `EXDEV` ("Invalid cross-device link"), kể cả bên trong
`/workspace`. Runner bổ sung gợi ý thứ hai cho trường hợp này, nêu ABI 1 là một nguyên
nhân có thể xảy ra (việc đổi tên tệp thực sự giữa hai hệ thống tệp cũng thất bại tương tự),
và bảng hỗ trợ bên dưới khuyến nghị ABI 2 trở lên cho quy trình tạm đặt tệp trong một
thư mục rồi đổi tên sang thư mục khác. Đổi tên trong cùng một thư mục hoạt động trên mọi ABI.

Gợi ý giữ nguyên mã thoát và không yêu cầu phê duyệt.

<a id="support-boundary"></a>
## Phạm vi hỗ trợ

Landlock là tính năng của nhân Linux. Wrapper cần ABI 1 trở lên.

| Nhân | ABI Landlock | Tính năng được dùng tại đây |
|---|---|---|
| < 5.13 | không có | không có chính sách: lệnh chạy không bị cô lập và wrapper thông báo điều đó qua stderr. Thay vào đó, `ARTEX_LANDLOCK=required` sẽ từ chối khi lỗi (mã thoát 126) |
| 5.13 – 5.18 | 1 | nhóm quyền đọc/ghi/thực thi |
| 5.19 – 6.1 | 2 | ABI 1 + `REFER` (đổi tên và liên kết giữa các thư mục) |
| 6.2 – 6.6 | 3 | ABI 2 + `TRUNCATE` (xem giới hạn cắt ngắn bên dưới) |
| 6.7 – 6.9 | 4 | ABI 3 + quy tắc kết nối/gắn TCP (không xử lý: proxy egress quản lý mạng nên socket vẫn không bị giới hạn ngoài các giới hạn của container) |
| 6.10 – 6.11 | 5 | ABI 4 + quy tắc ioctl thiết bị (không xử lý: ioctl vẫn không bị giới hạn) |
| 6.12 trở lên | 6+ | ABI mới hơn bổ sung phạm vi, UDP và quy tắc capability/namespace; gói này không xử lý các mục đó nên những thao tác này vẫn không bị giới hạn |

**Cắt ngắn tệp cần ABI 3 trở lên (Linux 6.2+).** Ngay cả ở chế độ `required`, ABI 1
và 2 vẫn có thể thực thi các giới hạn được hỗ trợ khác mà không cần
`LANDLOCK_ACCESS_FS_TRUNCATE`. Trên các nhân đó, tiến trình vẫn có thể cắt ngắn tệp
nếu quyền hệ thống tệp thông thường cho phép. Hãy dùng ABI 3 trở lên trên mọi worker
cần được bảo vệ theo cách này.

Phiên bản mặc định của các bản phân phối, giả định nhân của bản phân phối có
`CONFIG_SECURITY_LANDLOCK=y` và danh sách LSM bao gồm `landlock`:

| Môi trường | Nhân | Trạng thái |
|---|---|---|
| Ubuntu 22.04 LTS | 5.15 | được hỗ trợ (ABI 1) |
| Ubuntu 24.04 LTS | 6.8 | được hỗ trợ (ABI 4) |
| Debian 12 | 6.1 | được hỗ trợ (ABI 2) |
| RHEL 9 / Rocky 9 | 5.14 | phiên bản đủ mới; bản dựng vẫn có thể thiếu `CONFIG_SECURITY_LANDLOCK`, vì vậy hãy kiểm tra `landlock_abi` trong `GET /v1/health` |
| Docker Desktop (macOS/Windows) | máy ảo LinuxKit | kiểm tra `landlock_abi`; nhân của máy ảo, không phải máy chủ, quyết định |
| WSL2 | nhân Microsoft | kiểm tra `landlock_abi`; các nhân gần đây có hỗ trợ |
| gVisor (`runsc`) | ảo hóa | hỗ trợ Landlock của gVisor tùy phiên bản (các bản hiện tại hỗ trợ một phần ABI 1): `enforce` áp dụng những gì runtime chấp nhận và chạy lệnh không bị cô lập kèm cảnh báo nếu runtime từ chối; `required` từ chối khi lỗi. Dùng `off` để chủ động tắt trên các nút không muốn có cảnh báo |
| Podman / Docker rootless | nhân máy chủ | giống nhân máy chủ |
| Kubernetes với `ARTEX_KUBE_RUNTIME_CLASS=gvisor` | ảo hóa | giống gVisor; pod worker, không phải runner, quyết định |

<a id="runner-health"></a>
## Tình trạng runner

`GET /v1/health` báo cáo ABI của runner ngay cả khi backend không báo chế độ đã cấu hình.
Nếu backend không khả dụng, phản hồi 409 mặc định lược bỏ danh sách đường dẫn để
giữ thông báo lỗi ngắn trên các panel cũ. Dùng `GET /v1/health?details=1` để đưa
danh sách vào cả phản hồi 409.

| Trường | Ý nghĩa |
|---|---|
| `landlock_abi` | ABI mà tiến trình runner nhìn thấy. Giá trị 0 nghĩa là phép dò không tìm thấy ABI dùng được tại đó. |
| `landlock_mode` | Chế độ đã cấu hình. Chuỗi rỗng nghĩa là backend không báo chế độ. |
| `landlock_paths` | Chính sách cơ sở được biên dịch vào runner, gồm quyền rõ ràng và quyền kế thừa. Không bao gồm phê duyệt theo từng tác vụ. Trả về khi thành công kể cả ở chế độ `off`. |

A ABI lớn hơn 0 không xác nhận worker đã áp dụng chính sách. Pod Kubernetes có thể
chạy trên nút khác hoặc dưới runtime khác. Tương tự, ABI bằng 0 trên runner không
đưa ra kết luận chắc chắn nào về worker từ xa. Nếu **worker** không thể áp dụng chính
sách, `required` từ chối lệnh còn `enforce` cảnh báo rồi tiếp tục. Chỉ thông tin tình
trạng không thể xác định kết quả nào trong hai trường hợp này.

<a id="modes"></a>
## Các chế độ

**Kích hoạt trên Docker và Kubernetes cần #1394.** Trước đó, báo cáo tình trạng
có thể hiển thị ABI của runner và các đường dẫn cơ sở nhưng chế độ để trống. Chỉ
đặt biến này không bật cơ chế cô lập trên backend nào.

`ARTEX_LANDLOCK` trên `artex-runner` (được các tệp Compose chuyển tiếp từ `.env`,
hoặc dùng giá trị `sandbox.landlock` trong biểu đồ Helm) chọn một trong ba chế độ:

| Chế độ | Trên nhân hoặc runtime có thể thực thi | Trên nơi không thể thực thi |
|---|---|---|
| `enforce` (mặc định) | được cô lập | chạy lệnh không bị cô lập và in một dòng cảnh báo ra stderr cho mỗi lần exec; tác vụ vẫn tiếp tục |
| `required` | được cô lập | từ chối chạy lệnh, mã thoát 126, kèm nguyên nhân và cách xử lý |
| `off` | không bị cô lập | không bị cô lập, không cảnh báo |

Trên nhân được hỗ trợ, thư mục không tồn tại sẽ không được cấp thêm quyền. Cả hai
chế độ thực thi đều báo quyền bị bỏ qua qua stderr rồi áp dụng các quy tắc còn lại.
Thư mục cha không được cấp thêm quyền nào. Phê duyệt vẫn được lưu lại và lần cài
đặt chính sách tiếp theo sẽ kiểm tra lại thư mục.
Symlink hoặc tệp thông thường trong mục cấp quyền rõ ràng vẫn khiến lệnh dừng
(mã thoát 126). Các đường dẫn tùy chọn trong image cơ sở có thể không tồn tại.
Các quyền cấp thêm chỉ có thể bổ sung quyền đọc hoặc ghi.
Chế độ `off` bỏ qua chúng. Chế độ `required` chấp nhận ABI 1 và 2, nên không bảo đảm
[kiểm soát cắt ngắn tệp](#support-boundary).

Ở chế độ `enforce`, wrapper cảnh báo qua stderr trước khi tiếp tục mà không có
Landlock. Nhân không được hỗ trợ sẽ tạo cảnh báo tương tự như sau.

```
artex-exec-wrap: WARNING: landlock policy not applied (landlock: not supported by this kernel (need Linux 5.13+ with CONFIG_SECURITY_LANDLOCK)); the command runs without filesystem confinement. Set ARTEX_LANDLOCK=required to fail closed instead.
```

Đặt `ARTEX_LANDLOCK=required` nếu worker phải từ chối chạy khi không có Landlock.
Trên Kubernetes, việc từ chối được thể hiện bằng lệnh thất bại với mã thoát 126
và thông báo của wrapper. Runner vẫn có thể ở trạng thái khỏe mạnh.

Không có thay đổi nào khác giữa các chế độ: uid của container, rootfs chỉ đọc,
`cap-drop ALL`, no-new-privs, phạm vi mạng, chấm dứt khi hết thời gian chờ và công
tắc dừng khẩn cấp vẫn được giữ nguyên.

Container MCP không thuộc chính sách này. Đây là các image do quản trị viên cung cấp,
có mount riêng và khởi động với argv mà chúng được tạo để dùng (wrapper chạy không có
cờ chính sách), vì vậy image MCP được tạo trước bản phát hành này vẫn hoạt động mà
không cần dựng lại.

<a id="interactive-sessions"></a>
## Phiên tương tác

Ở chế độ `enforce`, kết quả tương tác thành công có trường `landlock_warning` nếu
worker báo việc thực thi bị suy giảm trong lần gọi đó. Cảnh báo được tách riêng khỏi
đầu ra của pane. Không có cảnh báo hoặc [tình trạng runner](#runner-health) đều không
chứng minh rằng phiên đã được cô lập.

Các công cụ tương tác chỉ dùng chính sách cơ sở, kể cả trong lúc dọn dẹp phiên.
Máy chủ tmux có thể tồn tại sau một yêu cầu và truyền các quyền của nó cho những
pane về sau. Khi nâng cấp từ bản thử nghiệm từng cấp quyền bổ sung cho phiên tương
tác, hãy thay thế các worker bị ảnh hưởng trước khi dựa vào ranh giới mới.

<a id="extra-paths-approval-and-audit"></a>
## Đường dẫn bổ sung, phê duyệt và kiểm toán

Phê duyệt tác vụ và bản ghi kiểm toán cần [#1506](https://github.com/BaaRai/ARTEX/pull/1506).

Danh sách cho phép được cố định trong image; một tác vụ có thể cần thêm một thư mục
(mount bộ dữ liệu, bộ nhớ đệm của công cụ). Quyền bổ sung cần có quyết định phê duyệt
rõ ràng. Yêu cầu hợp lệ trước tiên được bộ đánh giá dự phòng LLM của nền tảng xem xét:
kết quả `allow` tự động ghi nhận quyền, còn mọi kết quả khác (`ask`, `deny`, bộ đánh giá
bị tắt hoặc không khả dụng, lỗi hoặc phản hồi không hợp lệ) đều lưu yêu cầu ở trạng
thái chờ người vận hành. Các thư mục gốc được bảo vệ và đối số sai định dạng bị từ
chối trước khi xem xét.

Worker dùng cùng một descriptor để kiểm tra thư mục và áp dụng quy tắc.
Các quy tắc của image cơ sở vẫn có thể dùng symlink hệ thống như `/bin`.

**Bản kê.** `landlock.WorkerPolicy().Manifest()` liệt kê mọi đường dẫn cùng các quyền
mà quy tắc riêng của nó cấp (`explicit`) và các quyền thực tế sau khi hợp nhất với
quy tắc của thư mục cha (`effective`). Hai giá trị khác nhau ở nơi Landlock cộng dồn
quyền: `/usr/local/lib/artex-pycache` cấp quyền đọc+ghi, nhưng thực tế có đọc+ghi+thực
thi vì `/usr` phía trên cấp quyền thực thi.
Bản kê mô tả các quyền theo chính sách. Tùy chọn mount và quyền tệp có thể tiếp tục
giới hạn quyền truy cập.

<a id="task-requests-and-approvals"></a>
### Yêu cầu và phê duyệt tác vụ

Bảng `task_path_scope` và các tuyến API dưới đây được phát hành cùng #1506.
Chỉ báo cáo tình trạng không thể lưu hoặc phê duyệt yêu cầu.

**Yêu cầu.** Công cụ `path_access` cho phép mô hình khai báo thư mục mà tập lệnh cần
(`path`, `access=read|write`, `reason`). Phần mô tả cho biết worker chạy dưới Landlock
và liệt kê các quyền đã có, để mô hình không yêu cầu lại những quyền đó. Kết quả có
thể là một trong các trạng thái sau:

- `in_scope` — quyền hiệu lực đã bao gồm yêu cầu; không tạo bản ghi.
- `approved` — yêu cầu được phê duyệt và ghi nhận (`decided_by = 'model'`
  đối với lần xem xét LLM tự động, `'human'` nếu người vận hành xử lý đồng thời).
- `approval_pending` — yêu cầu được lưu trong `task_path_scope` với
  `approved_by_operator = false` và `decided_by = ''` (lần xem xét không cho phép,
  bị tắt hoặc không khả dụng, đã đạt giới hạn quyền cấp, hoặc hàng chờ tương tự đã
  tồn tại); đây không phải quyền được cấp và mô hình không được thăm dò lại hoặc thử
  lại lệnh bị từ chối. Mỗi hàng chỉ có một lần xem xét tự động tại một thời điểm;
  yêu cầu lặp lại cho hàng đang chờ không gọi bộ đánh giá thêm lần nữa.
- `denied` — đường dẫn là thư mục gốc được bảo vệ (`/app`, `/data`, `/keys`, `/root`,
  `/proc`, `/sys`, `/dev`); yêu cầu không được ghi lại. Đối số sai định dạng, trường
  trùng lặp hoặc tên trường không chuẩn (ví dụ `Path`) trả về `PATH_INVALID_INPUT`
  và không được ghi lại.

**Quản lý bản ghi.** Tuyến collection `/api/tasks/{id}/path-scope` dùng cho GET và POST.
DELETE cần ID bản ghi tại `/api/tasks/{id}/path-scope/{row}`.
GET liệt kê mọi yêu cầu và quyết định ở dạng JSON; POST ghi nhận quyền được người
vận hành phê duyệt. Không có trang riêng để phê duyệt đường dẫn.
Chỉ các hàng đã phê duyệt mới được chuyển đến runner: `approved_by_operator = true`
(do người vận hành quyết định, `decided_by = 'human'`) hoặc `decided_by = 'model'`
(được lần xem xét tự động phê duyệt). Panel đọc các phê duyệt cho từng lệnh trực tiếp.
Runner xác thực lại từng quyền (`landlock.ValidateGrantPath`) và chuyển tiếp dưới dạng
`--allow-read=` hoặc `--allow-write=`. Wrapper hợp nhất các quyền này với chính sách
cơ sở cho tiến trình và các tiến trình con. Xem [giới hạn phiên tương tác](#interactive-sessions).

**Thu hồi quyền truy cập.** Panel khóa các hàng đã phê duyệt trong suốt yêu cầu trực
tiếp gửi đến runner. Mỗi panel có thể khóa tối đa tám yêu cầu như vậy cùng lúc. Các
yêu cầu khác chờ mà không giữ kết nối cơ sở dữ liệu và kiểm tra lại phê duyệt trước
khi gửi đi. Lệnh không có quyền bổ sung không dùng các vị trí này.

Trong khi quyền cấp đang được sử dụng, POST cho cùng đường dẫn và quyền truy cập hoặc
DELETE quyền đó sẽ trả về HTTP 409. Quyền hiện có và ghi chú không thay đổi.
Thử cập nhật hoặc xóa lại sau khi yêu cầu kết thúc.
DELETE thành công ngăn các lần gửi sau dùng phê duyệt đó. Thao tác này không thể thu
hồi quyền từ tiến trình đang chạy hoặc tiến trình con của chúng, cũng không thể xác
nhận runner mất kết nối đã dừng. Hãy dừng worker nếu cần cô lập ngay lập tức.

Mỗi tác vụ được phê duyệt tối đa 16 quyền cấp
(`sandbox.MaxPathGrants`); lần xem xét tự động sẽ từ chối quyền thứ 17 và lưu thành
hàng chờ kèm lý do. POST của người vận hành cũng bị từ chối khi đạt cùng giới hạn cho
đến khi một quyền khác bị gỡ bỏ.

**Kiểm toán.** [Báo cáo tình trạng](#runner-health) mô tả chính sách cơ sở.
`GET /api/tasks/{id}/path-scope` liệt kê mỗi đường dẫn và loại quyền truy cập trên
một hàng. `decided_by` để trống khi đang chờ, là `model` khi được phê duyệt tự động
và `human` khi do người vận hành quyết định.
Ghi chú yêu cầu, ghi chú quyết định của người vận hành (`reason`), lý do quyết định
của lần xem xét tự động (`decision_reason`) và thông tin kiểm toán
(`decision_audit`: hành động, thông điệp, ID hồ sơ, mã băm cấu hình, đầu vào mô hình
và mã băm, câu trả lời của bộ đánh giá ở chế độ đóng, cờ dự phòng) được lưu riêng.
`decision_audit` của yêu cầu đang chờ vẫn được giữ lại nếu sau đó người vận hành xử
lý yêu cầu. Đây không phải lịch sử sự kiện. Yêu cầu đang chờ không cấp quyền. Không
chế độ xem nào xác nhận một worker cụ thể đã áp dụng thành công chính sách.

**Cấu hình.** `ARTEX_LANDLOCK` chọn [chế độ](#modes). Phê duyệt được giới hạn theo
từng tác vụ. Việc xem xét đường dẫn tự động dùng lại cấu hình bộ đánh giá dự phòng
LLM (`GET /api/intercept/judge`, `PUT /api/intercept/judge`): bộ đánh giá đang bật ở
chế độ đóng sẽ hỏi các câu hỏi cố định; mọi lỗi, hết thời gian chờ hoặc phản hồi không
hợp lệ đều trở thành `ask`; kết quả `model_fallback` không bao giờ tự động phê duyệt,
kể cả khi đã cấu hình hành động dự phòng tùy ý. Chỉ kết quả `allow` hợp lệ, không qua
dự phòng mới cấp quyền cho đường dẫn; mọi trường hợp khác phải chờ người vận hành.
Bộ đánh giá nhận các đối số chuẩn hóa theo dạng chuẩn được lưu lại (`path`, `access`,
`reason` đã loại khoảng trắng thừa), và phê duyệt tự động chỉ được hoàn tất nếu cùng
phiên bản cấu hình bộ đánh giá (bao gồm mô hình, điểm cuối và thông tin xác thực của
hồ sơ mô hình đã phân giải) vẫn được bật và không thay đổi trong giao dịch hoàn tất.
Nếu bộ đánh giá bị tắt/thay đổi hoặc hồ sơ đổi cấu hình nhưng giữ nguyên ID trong khi
lệnh đang chạy, kết quả cho phép sẽ chuyển thành yêu cầu chờ người vận hành.

<a id="upgrading"></a>
## Nâng cấp

Các bước triển khai này áp dụng cho bản phát hành Docker và Kubernetes có #1394.

**Nâng cấp panel có [#1506](https://github.com/BaaRai/ARTEX/pull/1506).**
[Sao lưu cơ sở dữ liệu và thư mục khóa](OPS.md#3-backup-and-restore)
trước khi nâng cấp. Panel áp dụng các migration 0045–0047 khi khởi động.
Panel không có các migration đó sẽ từ chối khởi động với cơ sở dữ liệu đã nâng cấp.
Riêng các thay đổi runner trong #1394 không cần migration cơ sở dữ liệu.

Chính sách nằm trong tệp nhị phân `artex-exec-wrap` đi kèm `artex-worker`, còn
`artex-runner` đọc chế độ. Trên cả hai backend, khi chế độ thay đổi, worker của các
tác vụ bị ảnh hưởng sẽ được thay thế ở lệnh tiếp theo: mỗi worker lưu lại chế độ mà
nó được tạo ra (nhãn Docker hoặc chú giải Kubernetes), và runner thay thế worker
được tạo ở chế độ khác vì các tiến trình nền và phiên tmux tương tác của nó được
khởi chạy theo chính sách cũ. Volume `/workspace` được giữ nguyên.

1. Cập nhật đồng thời `artex-worker`, `artex-runner` và `artex-egress-proxy` như
   mô tả trong [SANDBOX.md](SANDBOX.md). Với bản phát hành có #1506, hãy cập nhật
   cả panel (`artex`) trong cùng đợt triển khai.
   Với bản cài đặt GHCR, hãy hợp nhất `docker-compose.ghcr.yml` của bản phát hành
   vào bản sao cục bộ để runner nhận `ARTEX_LANDLOCK` từ `.env`. Chỉ tải image mới
   sẽ giữ nguyên các thiết lập Compose cũ.
   Trên Kubernetes, nâng cấp bản phát hành Helm trong cùng bước: chính sách admission
   của biểu đồ cho phép chú giải `artex.landlock` của worker; nếu dùng runner mới với
   biểu đồ cũ, máy chủ API sẽ từ chối các pod worker.
2. Worker hiện có được tự động thay thế ở lệnh tiếp theo của tác vụ: worker được tạo
   trước khi ghi nhận chế độ (hoặc theo chế độ khác) không thể dùng lại, còn
   `/workspace` được giữ nguyên sau khi thay thế. Các phiên tương tác của tác vụ kết
   thúc cùng worker cũ; đây là chủ đích vì chúng được khởi chạy theo chính sách cũ.
   Chỉ cần dọn dẹp container thủ công nếu người vận hành muốn dừng ngay công việc nền
   đang chạy.
3. Kiểm tra nhật ký khởi động của runner để biết chế độ và ABI máy chủ. Các bản phát
   hành có #1398 cũng báo cáo `landlock_abi` và `landlock_mode` trong
   `GET /v1/health`. Chọn `enforce` (mặc định), `required` hoặc `off` cho máy chủ.

Không cần dựng lại image MCP: các lệnh của chúng vẫn dùng argv mà chúng được tạo
để chạy, không có cờ chính sách.

**Khôi phục panel sau #1506.** Để quay lại panel cũ hơn các migration này, hãy khôi
phục bản sao lưu được tạo trước khi nâng cấp vào cơ sở dữ liệu trống rồi mới khởi động.
Các thay đổi sau khi sao lưu sẽ không có trong cơ sở dữ liệu đã khôi phục.

**Khôi phục runner.** Runner cũ hơn tính năng này không ghi hoặc cập nhật dấu chế độ
của worker (nhãn Docker `artex.landlock`, chú giải Kubernetes `artex.landlock`),
đồng thời khởi chạy lệnh không có cờ chính sách, vì vậy worker chạy lệnh mà không bị
cô lập. Nếu khôi phục `artex-runner` rồi sau đó nâng cấp lại, worker có dấu mà runner
cũ vẫn giữ lại tiếp tục hiển thị chế độ ban đầu: hãy thay worker của tác vụ đó trước
khi dựa vào chính sách nghiêm ngặt hơn cho các phiên hiện đang chạy.
Worker do runner cũ tạo mới hoàn toàn không có dấu và sẽ được tự động thay thế.
Thứ tự ngược lại cũng không gây vấn đề: image worker được dựng từ bản phát hành này
nhưng chạy bởi runner cũ sẽ không nhận cờ và tiếp tục hành vi trước chính sách cho đến
khi runner được nâng cấp (image worker *cũ hơn* sẽ từ chối cờ với mã thoát 2, vì vậy
các worker đó được thay thế ở lần dùng đầu tiên).

<a id="testing"></a>
## Kiểm thử

Chạy các kiểm tra nhân trên **Linux**. Go loại trừ các bài kiểm thử chỉ dành cho Linux
trên nền tảng khác, kể cả khi đặt `ARTEX_LANDLOCK_TEST=1`. Bài kiểm thử chính sách cần
một thư mục tạm có quyền thực thi. Các bài kiểm thử wrapper cũng cần `/tmp` có quyền
ghi và thực thi, cùng `/dev/shm` và `/var/tmp` có quyền ghi.

```bash
go test ./landlock ./cmd/artex-exec-wrap ./sandbox
ARTEX_LANDLOCK_TEST=1 go test -count=1 -v ./landlock ./cmd/artex-exec-wrap
```

Lần chạy thứ hai xem việc Landlock không khả dụng và thiếu fixture của wrapper là lỗi.
Kiểm tra kết quả chi tiết của từng bài kiểm thử.

Các kiểm tra Docker bên dưới cần [#1394](https://github.com/BaaRai/ARTEX/pull/1394).
Nếu thiếu thay đổi này, bộ lọc kiểm thử sẽ không khớp bài nào. Dùng máy chủ Docker
Linux có Docker CLI cùng image `artex-worker:local` và `artex-egress-proxy:local`
từ lần checkout này. Chạy cả hai bài kiểm thử và xác nhận mỗi bài báo `PASS`. Bài
đầu kiểm tra chính sách worker. Bài thứ hai kiểm tra `enforce`, `required` và `off`
khi Landlock không khả dụng; bài này bỏ qua nếu thiếu Docker CLI.

```bash
ARTEX_SANDBOX_DOCKER_TEST=1 go test -count=1 -v ./sandbox -run '^(TestDockerSandboxLandlockPolicy|TestDockerLandlockModesOnUnsupportedKernel)$'
```

Bài kiểm thử cô lập trong `sandbox/docker_e2e_test.go` cũng kiểm tra việc ghi và nhập
bytecode Python (tiền tố pycache), nên chính sách phải cho phép ghi tại đó.
Các bài kiểm thử đơn vị của chính sách kiểm tra trực tiếp `/mnt/extra` và quyền đọc
trên `/etc` bao phủ thư mục CA dùng để thu thập. Các bài kiểm thử thu thập của Docker
kiểm tra riêng mount CA chỉ đọc. Bài kiểm thử cô lập không mount cả hai đường dẫn này.

<a id="not-covered"></a>
## Những gì không được bao phủ

- **Mạng.** Proxy egress theo từng tác vụ và phạm vi tác vụ quản lý phần này; không
  dùng quy tắc TCP của Landlock (ABI 4), vì vậy lệnh vẫn có thể mở các socket mà
  proxy cho phép.
- **Ioctl thiết bị.** Các ioctl thiết bị (ABI 5) không bị giới hạn; `/dev/kvm` chỉ
  được chuyển cho worker khi người vận hành bật `ARTEX_WORKER_KVM`.
- **Thực thi mã tùy ý trong phạm vi chính sách.** Lệnh vẫn có thể chạy bất kỳ thứ gì
  trong `/workspace`, ghi vào đó và dùng lưu lượng egress mà phạm vi tác vụ đã phê
  duyệt. Đây là ranh giới ngăn quyền hạn được cấp ngầm, không phải bằng chứng an toàn.
- **Tệp thực thi ẩn danh.** Landlock kiểm soát `EXECUTE` trên các inode mà nó nhìn
  thấy; vì vậy quy tắc thực thi không từ chối tệp nhị phân được tạo bằng
  `memfd_create` rồi khởi chạy bằng `fexecve`. Điều này không đem lại thêm quyền: chương
  trình mới vẫn kế thừa miền cô lập và không thể truy cập đường dẫn ngoài chính sách.
- **`ARTEX_SANDBOX=off`.** Ở chế độ suy giảm này, lệnh chạy trên panel và không có
  chính sách worker.
- **Container MCP có trạng thái.** Đây là các container riêng với mount riêng, được
  khởi chạy không có cờ chính sách và không thuộc phạm vi chính sách này.
- **Tính toàn diện ở cấp nhân.** Landlock bảo vệ quyền truy cập hệ thống tệp. Nó
  không ảo hóa nhân và không thay thế container, seccomp hoặc proxy egress.
