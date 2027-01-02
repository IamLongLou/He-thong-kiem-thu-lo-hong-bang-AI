# Chính sách bảo mật

[Tiếng Việt](SECURITY.md) · [Deutsch](docs/i18n/SECURITY.de.md) · [日本語](docs/i18n/SECURITY.ja.md) · [Русский](docs/i18n/SECURITY.ru.md) · [简体中文](docs/i18n/SECURITY.zh-CN.md)

## Phiên bản được hỗ trợ

ARTEX là công cụ kiểm thử xâm nhập tự động. Bản sửa lỗi bảo mật chỉ được cung cấp cho nhánh phát hành chính thức mới nhất. Nhánh `main` không được xem là bản phát hành ổn định và có thể thay đổi bất cứ lúc nào.

Chỉ nhánh phát hành mới nhất nhận được bản sửa lỗi bảo mật. Các bản phát hành cũ không được cập nhật; vui lòng nâng cấp lên bản mới nhất.

Lưu ý:
- Vui lòng nâng cấp lên bản mới nhất trước khi báo cáo lỗ hổng.
- Các bản fork, bản dựng tùy chỉnh từ commit bất kỳ và phiên bản đã sửa đổi không thuộc phạm vi hỗ trợ chính thức.

## Báo cáo lỗ hổng

**Không tạo issue công khai để báo cáo lỗ hổng bảo mật.**

Đăng nhập GitHub và dùng [biểu mẫu báo cáo lỗ hổng riêng tư](https://github.com/BaaRai/ARTEX/security/advisories/new). Bạn cũng có thể mở biểu mẫu từ thẻ **Security and quality** của kho mã nguồn, trong mục **Advisories** → **Report a vulnerability**. Đây là kênh báo cáo duy nhất.

Vui lòng cung cấp:
- Mô tả lỗ hổng và tác động dự kiến.
- Phiên bản ARTEX và/hoặc mã băm commit.
- Môi trường chạy (hệ điều hành, Docker/chạy cục bộ, PostgreSQL, nhà cung cấp LLM, v.v.).
- Các bước tối thiểu để tái hiện (PoC).
- Nhật ký, ảnh chụp màn hình hoặc lưu lượng mẫu đã **loại bỏ dữ liệu nhạy cảm**.
- Đề xuất khắc phục, nếu có.

**Không gửi** dữ liệu thực của bên thứ ba, thông tin xác thực, token, dữ liệu khách hàng hoặc nội dung nhạy cảm chưa được che/xóa.

## Phạm vi và kiểm thử được ủy quyền

ARTEX là công cụ kiểm thử an ninh tấn công. Chỉ kiểm thử trên:
- Bản triển khai ARTEX của chính bạn trong phòng thí nghiệm hoặc môi trường cục bộ;
- Hệ thống thuộc quyền sở hữu của bạn;
- Mục tiêu được ủy quyền rõ ràng bằng văn bản (chương trình săn tiền thưởng lỗi, hợp đồng kiểm thử xâm nhập, v.v.).

Nghiêm cấm kiểm thử, quét hoặc khai thác hệ thống của bên thứ ba khi chưa được ủy quyền rõ ràng. Báo cáo vi phạm nguyên tắc này có thể bị đóng mà không xử lý.

## Dữ liệu đầu vào đáng tin cậy và thực thi phạm vi

ARTEX tin cậy tệp đầu ra của trình quét (`output.json`) mà `ingest_bbot` đọc. Trường `scope_distance` trong các sự kiện liên quan đến phạm vi là kết luận của chính trình quét và được nhập nguyên trạng: sự kiện được trình quét đánh dấu nằm trong phạm vi (theo cấu hình `-s`/`--no-scope` của nó) được xem là nằm trong phạm vi mà không được đối chiếu lại với bộ quy tắc của ARTEX.

Ranh giới tin cậy được thực thi khi thêm tài sản là `insert_assets`; hàm này đưa mọi mục ứng viên qua `EvaluateAssetGate`: quy tắc chặn luôn có hiệu lực, còn danh sách cho phép của tác vụ được áp dụng nếu đã cấu hình. Mục bị từ chối sẽ trả về lỗi `insertion forbidden` cho tài sản đó và không bao giờ được thêm vào, do đó không thể đi vào quá trình thực thi tác vụ. `in_scope_not_asset` trong kết quả `ingest_bbot` là một số đếm khác: các sự kiện nằm trong phạm vi nhưng không phải loại tài sản (chẳng hạn như phát hiện).

Khoảng trống đã biết: nếu tác vụ không có danh sách cho phép thì không có quy tắc cho phép nào được áp dụng (các quy tắc chặn vẫn chạy), và mọi máy chủ trong sự kiện nằm trong phạm vi nhưng không bị chặn sẽ được đưa vào đồ thị dưới dạng tài sản. Người vận hành chỉ dựa vào quy tắc phạm vi của trình quét nên cấu hình danh sách cho phép cho từng tác vụ hoặc rà soát `output.json` trước khi đưa dữ liệu vào ARTEX. Việc đối chiếu các sự kiện đã nhập với bộ quy tắc riêng của ARTEX sẽ làm thay đổi ý nghĩa của các cấu hình trình quét hiện có đối với những người vận hành đó; vì vậy đây được xem là vấn đề thiết kế cần cân nhắc (xem #317), không phải lỗ hổng được chấp nhận.

## Liệt kê mô hình qua kết nối đi ra (`POST /api/llm/models`)

`POST /api/llm/models` lấy danh sách mô hình từ điểm cuối của nhà cung cấp và proxy HTTP tùy chọn được gửi trong yêu cầu. Theo mặc định, ARTEX chỉ cho phép URL `http` và `https` có tên máy chủ phân giải hoàn toàn thành địa chỉ IP công khai (chặn loopback, mạng riêng RFC1918, IPv6 unique-local `fc00::/7`, địa chỉ link-local/metadata đám mây như `169.254.169.254`, địa chỉ không xác định và multicast, CGNAT `100.64.0.0/10`, dải kiểm thử `198.18.0.0/15`, `192.0.0.0/24` và khối dành riêng `240.0.0.0/4`; địa chỉ NAT64 `64:ff9b::/96` hoặc 6to4 `2002::/16` được đánh giá theo địa chỉ IPv4 chứa bên trong), đồng thời áp dụng các kiểm tra tương tự cho chuyển hướng và tại thời điểm kết nối. Nếu điểm cuối trả về trạng thái khác 200, hệ thống chỉ báo trạng thái chứ không trả về nội dung phản hồi. Địa chỉ Ollama cục bộ mặc định có sẵn (`http://127.0.0.1:11434/v1`) chỉ được cho phép khi yêu cầu để trống `base_url` đối với nhà cung cấp `ollama`.

Người vận hành dùng cổng LLM tự lưu trữ hoặc Ollama trên mạng LAN hay cầu nối Docker có thể cho phép các điểm cuối cụ thể bằng `ARTEX_LLM_PRIVATE_ENDPOINTS`, một danh sách phân tách bằng dấu phẩy gồm các mục `host:port` chính xác (ví dụ: `127.0.0.1:11434,host.docker.internal:11434,192.168.1.10:11434`). URL có `host:port` khớp với một mục có thể phân giải thành địa chỉ loopback hoặc riêng tư, hay địa chỉ thuộc `100.64.0.0/10` hoặc `198.18.0.0/15` (mạng phủ hoặc bộ phân giải IP giả); các giới hạn giao thức, chặn link-local/metadata đám mây, các dải dành riêng khác nêu trên và kiểm tra chuyển hướng vẫn được áp dụng; mọi trường hợp khác tiếp tục bị từ chối. Để `ARTEX_LLM_PRIVATE_ENDPOINTS` không được đặt hoặc để trống sẽ duy trì chính sách nghiêm ngặt chỉ cho phép địa chỉ công khai. `0.0.0.0/8` cũng bị từ chối theo mặc định, nhưng điểm cuối được liệt kê có thể phân giải thành địa chỉ duy nhất `0.250.250.254` trong dải này mà OrbStack cấp cho `host.docker.internal`.

## Cô lập tiến trình của tác tử

### Đích đến trong mạng quản trị

Lưu lượng đi ra của tác vụ khi bật `ARTEX_SANDBOX=required` từ chối các dải `100.64.0.0/10` và
`fd7a:115c:a1e0::/48`, bao gồm cả dạng IPv4-mapped và NAT64/6to4 tiêu chuẩn.
Ngay cả CIDR chính xác của tác vụ hoặc `0.0.0.0/0` / `::/0` cũng không thể mở các dải này.
Quy tắc áp dụng cho proxy worker và công cụ của panel dùng `sandbox.EgressPolicy`;
quy tắc không bổ sung cơ chế cô lập mạng cho chế độ chạy tắt sandbox hoặc dịch vụ
browser/MCP bên ngoài. Hãy đặt các dịch vụ đó sau chính sách mạng riêng.

Thông báo HTTP/SMTP và cầu nối trò chuyện Telegram cũng từ chối các dải tương tự
tại thời điểm kết nối. Với tích hợp tự lưu trữ, đặt
`ARTEX_NOTIFY_PRIVATE_ENDPOINTS` thành danh sách phân tách bằng dấu phẩy gồm các mục `host:port` chính xác,
ví dụ `relay.example:443,[fd7a:115c:a1e0::42]:8443`. Sau khi thêm hoặc xóa mục,
khởi động lại panel với biến môi trường đã cập nhật. Khi dùng Compose,
tạo lại container panel: `docker compose restart` vẫn giữ biến môi trường cũ.
Tên máy chủ ngoại lệ phải là ASCII (dùng Punycode cho tên miền quốc tế hóa)
và không phân biệt chữ hoa/chữ thường; dấu chấm ở cuối phải khớp vì nó làm thay đổi
cách tìm kiếm DNS. Bắt buộc chỉ định cổng, kể cả cổng mặc định.
Địa chỉ IPv6 dạng literal có thể gồm zone giao diện, ví dụ
`[fd7a:115c:a1e0::42%eth0]:443` (dùng ký tự `%` nguyên dạng, không dùng `%25` đã mã hóa URL).
Zone phân biệt chữ hoa/chữ thường và phải khớp chính xác; mục có zone không
cấp quyền truy cập địa chỉ không có zone hoặc giao diện khác.
Mục không hợp lệ không cấp quyền nào. Thiết lập này chỉ mở các dải mạng quản trị,
không mở đích loopback/link-local/metadata. `ARTEX_NOTIFY_ALLOW_LOCAL` cũng không
mở các dải mạng quản trị. Việc phân giải DNS qua resolver đã cấu hình và
các liên kết bảng điều khiển trong tin nhắn vẫn hoạt động.

Tích hợp LLM vẫn dùng chính sách riêng `ARTEX_LLM_PRIVATE_ENDPOINTS`.
Không danh sách cho phép dịch vụ nào cấp quyền truy cập cho công cụ tác vụ.
Sau khi áp dụng bản nâng cấp, các mục tiêu mạng quản trị từng nằm trong phạm vi sẽ bị từ chối.

Khi nâng cấp, dừng các tác vụ bị ảnh hưởng và chấm dứt container/Pod worker cùng
proxy cũ; xác nhận chúng đã dừng nhưng giữ nguyên volume workspace. Nâng cấp
đồng bộ mọi bản sao panel, runner, ảnh proxy và biểu đồ Kubernetes; xác nhận không
còn tiến trình panel cũ. Chỉ khởi động lại runner là chưa đủ: Kubernetes có thể
tiếp nhận các proxy đang chạy với ảnh và môi trường cũ, còn quá trình dọn dẹp khi
Docker khôi phục có thể thất bại.
Trước khi tiếp tục các lệnh của tác vụ bị ảnh hưởng, hãy tạo lại và xác minh sandbox:
proxy phải dùng ảnh đã cập nhật và `ARTEX_NEVER_CIDRS` phải chứa các dải quản trị
cùng những dạng địa chỉ chứa bên trong đã nêu trên. Trên Kubernetes, cũng xác minh
NetworkPolicy theo từng tác vụ loại trừ các dải đó; bước kiểm tra admission của Helm
kiểm tra thao tác ghi đối tượng chứ không cập nhật Pod hiện có. Trạng thái sẵn sàng
không đủ để xác minh việc chặn: hãy kiểm tra bằng fixture có kiểm soát. Đồng thời
xác minh công cụ panel từ chối đích quản trị có kiểm soát ngay cả khi phạm vi tác vụ
có chứa đích đó, và xác minh panel từ chối gửi thông báo nếu không có ngoại lệ điểm cuối tương ứng.
Giữ các tác vụ ở trạng thái dừng nếu việc thay thế hoặc xác minh thất bại.

CGNAT được dùng chung với các mạng khác; những dải này không nhận diện mọi tuyến
tailnet. Bộ định tuyến mạng con có thể cung cấp các tiền tố khác. CIDR được bảo vệ
tùy chỉnh và ngoại lệ riêng theo tác vụ nằm ngoài chính sách ban đầu này; phạm vi
RFC1918 không liên quan và hành vi thông báo không thay đổi.

### Executor isolation

The server runs as root, but the processes an agent starts (Bash, the interactive shell, custom tools and stdio MCP servers) run as the unprivileged uid and gid set by `-exec-uid` and `-exec-gid` (default 10001). Only the run directories and their own home (`<data>/exec-home`) are writable by them. No agent working directory is an ancestor of another: the main agent and the planner work in `tasks/<id>/main`, a worker in `tasks/<id>/i<N>`, a chat in `sessions/<id>`. Their parents (`tasks/`, `sessions/` and `tasks/<id>`) are root:root 0755, so the executor cannot create, rename or remove an entry there, and only the leaves are shared with the executor group (setgid, 0775); with the drop active the server creates each level without following a symlink. With `ARTEX_SANDBOX=required`, `tasks/<id>` is also the `/workspace` of the task's containers, which run as the executor uid: when an agent of the task starts, the server makes it root with the executor group, 3775 (setgid and sticky), so a container can add entries there and cannot rename or remove a run directory. `artex-runner` still gives the directory to that uid when it starts a container, and until the next agent of the task starts, its processes can rename the run directories too. Entries that a task already had directly under `tasks/<id>/` before this layout (uploads, files the main agent wrote there) are not moved and are shared with the executor group again, at start-up and on archive restore, so for tasks in progress too, while `tasks/<id>` itself stays root:root 0755: the main agent's new run directory `main/` is empty on its first turn, and the earlier artifacts stay under `tasks/<id>/` and are reached through Bash only. `keys/` (`jwt.key`, `secret.key`), the config file and the MITM CA key are root-only, and the server's environment block no longer carries `ARTEX_PG_DSN`, `ARTEX_SECRET_KEY`, the LLM API keys or the LLM proxy and base URLs (Linux). The agent's file tools (Read, Write, Edit, MultiEdit, LS, Glob, Grep) run inside the server but reach only the run's working directory, for a worker also the `shared` directory of its task, and for Read, LS and Grep alone the spill directory of the run's own task or chat session (see below): paths are opened through `os.Root`, so absolute paths elsewhere, `..` and symlinks leading out are refused, and a working directory reached through any symlink is refused. The executor cannot replace a run directory or one of its parents, so the race that remains is the swap between an `EvalSymlinks` check and the open of a file inside a run directory, which the executor can do only inside a leaf (every executor process has the same identity, so this is any leaf, never a leaf itself or its parents). `ingest_bbot` reads its file through the same confinement. Custom-tool scripts are protected only when the executor privilege drop is active: they are then written to `<data>/exec-scripts`, a root-owned directory the executor can read and cannot change; with the drop disabled they still go to `.tools/` under the run directory. Command-output spills (the full output of a tool call over the size cap, written by Norma inside the server) follow the same rule: with the drop active they go to a root-owned directory per task or chat session outside the run directory, `<data>/spill/tasks/<id>` or `<data>/spill/sessions/<id>` (root with the executor group, 0750, below root:root 0755 parents), which is deleted and archived with the task, or deleted with the conversation. The executor cannot create, rename or remove an entry there. Norma writes a spill file 0600 and the server makes it root with the executor group, 0640, when the tool call returns: the agent reads it with Read, LS or Grep, by its absolute path, or with Bash where its shell sees the data directory. The file tools take the task or session from the run, not from the path, so the spill of another task or session is refused, and Write, Edit, MultiEdit and Glob are refused there. All agents of a task share its spill directory. With the drop disabled spills still go to `cmd-output/` under the run directory. Residual, not closed here: the other root reads and writes by path remain open, and a symlink the executor places can redirect them, so root may read or write outside the workspace. They are `ingest_scan_output` (a root read by path), chat uploads under the `tasks/<id>/main/uploads/` or `sessions/<id>/uploads/` directories, task archive packaging (`lstat` then open by path), and the background-task output that Norma writes inside the server under `os.TempDir()/norma` (`<tmp>/norma/<session>/tasks/`), a path ARTEX does not choose: with the drop active the server creates that directory root:root 0755 at start-up, before any agent process runs, and refuses to start when it is a symlink or not a directory, or when a pre-existing `<tmp>/norma` is one the executor can write (this can refuse a start that worked before; the operator remedy is to remove that directory or set `TMPDIR` to a directory the executor cannot write; ARTEX never modifies or deletes the directory), but a directory already there under another owner is used as found, with a warning in the log. `TMPDIR` must be a root-controlled path: the start-up check follows `TMPDIR` and inspects `<tmp>/norma` and its immediate parent only, so a symlink or an ancestor below a directory the executor can write is not detected, and POSIX ACLs are not inspected. The `ask_operator` image staging is narrower than those. It creates `tasks/<id>/uploads` with `Mkdir` and checks it with `Lstat` (a symlink or anything that is not a directory is refused), gives the copy a random name `ask-operator-<unixnano>-<8 hex>.<ext>` created with `O_EXCL` and mode 0640, so it never overwrites a file, and opens the source only when the `Lstat` of the path and the `Stat` of the opened file agree (`os.SameFile`). What remains there: a directory component inside the run directory can be swapped for a symlink between the check and the open, so root can still read a file outside the run directory and stage a copy of it; an `uploads/` directory that existed before start-up or an archive restore is shared with the executor group and stays group-writable, so a staged copy can be replaced after it is written and the operator may see another image; with `fs.protected_hardlinks=0` a hard link to a file the executor cannot read is copied; and a FIFO swapped in after the `Lstat` blocks the call. The Docker image has no setuid programs and `docker-compose.yml` sets `no-new-privileges`. These are a containment layer, not a sandbox: an executor can still read world-readable files under the data directory, reach the loopback API and the database if the network allows it, and use any credential it was given through the platform. Persistence tools (custom tools, MCP servers, skills) need operator approval by default.

### Quy tắc tích hợp sẵn để chặn lệnh phá hoại

Các quy tắc chặn lệnh phá hoại `[built-in]` được nạp sẵn (bao gồm `rm -rf`, đường dẫn hệ thống quan trọng, `find -delete`, `shutil.rmtree`, xóa dữ liệu đĩa, lệnh SQL `DROP` và yêu cầu HTTP phá hoại) là chốt cảnh báo bổ sung cho các cách viết lệnh phá hoại phổ biến hoặc vô ý; chúng không phải ranh giới bảo mật toàn diện ở cấp syscall. Lệnh chạy trong trình thông dịch không bị giới hạn hoặc thông qua script tùy ý vẫn có thể thực hiện thay đổi tương đương trên hệ thống tệp hoặc trạng thái mà không khớp mọi mẫu. Người vận hành cần cơ chế cô lập cứng cho hệ thống tệp và tiến trình phải chạy với `ARTEX_SANDBOX=required` (container worker riêng cho từng tác vụ, hệ thống tệp gốc chỉ đọc và chỉ `/workspace` có quyền ghi). Cơ chế thực thi Landlock được cấu hình riêng trên `artex-runner` qua `ARTEX_LANDLOCK`: chế độ `enforce` mặc định sẽ hạ cấp sang chạy không cô lập kèm cảnh báo nếu worker không thể áp dụng Landlock. Vì vậy, người vận hành cần cơ chế cô lập Landlock theo kiểu từ chối khi lỗi phải đặt thêm `ARTEX_LANDLOCK=required` trên runner và xác minh kernel/runtime của worker có hỗ trợ Landlock.

## Kỳ vọng về quy trình

Đây là dự án mã nguồn mở được duy trì tùy theo nguồn lực sẵn có. Chúng tôi cố gắng xác nhận đã nhận báo cáo trong khoảng một tuần và cập nhật tiến độ cho bạn, nhưng không thể bảo đảm thời hạn phản hồi hoặc khắc phục cụ thể.

## Nếu báo cáo được chấp nhận

- Chúng tôi sẽ mở **GitHub Security Advisory** riêng tư để phối hợp xử lý.
- Chúng tôi sẽ xác định bản phát hành có chứa bản sửa lỗi khi bản đó được công bố.
- Chúng tôi có thể đề nghị cấp **CVE** nếu lỗ hổng đáp ứng điều kiện.
- Nếu bạn muốn, chúng tôi sẽ ghi nhận bạn hoặc tổ chức của bạn trong advisory.
- Thời điểm công bố mặc định là **90 ngày** sau khi có bản sửa lỗi, hoặc sớm hơn nếu hai bên đồng ý. Nếu lỗ hổng đang bị khai thác trên thực tế, chúng tôi có thể công bố sớm hơn.

## Nếu báo cáo bị từ chối

Chúng tôi sẽ giải thích lý do, chẳng hạn:
- Đây không phải lỗ hổng bảo mật mà là hành vi được thiết kế.
- Vấn đề nằm ngoài phạm vi ARTEX (ví dụ: lỗi của nhà cung cấp LLM, PostgreSQL, Docker hoặc trình duyệt).
- Không đủ thông tin để tái hiện vấn đề.
- Báo cáo chỉ nêu rằng “công cụ có thể bị sử dụng sai mục đích” mà không xác định lỗi kỹ thuật cụ thể trong ARTEX.

Khi phù hợp, chúng tôi có thể chuyển báo cáo thành issue công khai về gia cố bảo mật hoặc yêu cầu tính năng.

## Ngoài phạm vi

Những trường hợp sau thường **không** được xem là lỗ hổng bảo mật của ARTEX:
- Tấn công hoặc quét hệ thống bạn không sở hữu hoặc không được ủy quyền kiểm thử.
- Self-XSS, spam hoặc brute-force không gây tác động thực tế.
- Tấn công DoS/DDoS quy mô lớn hoặc làm cạn kiệt tài nguyên.
- Tấn công phi kỹ thuật nhắm vào người duy trì hoặc người dùng.
- Vấn đề chỉ tồn tại trong gói phụ thuộc của bên thứ ba và không ảnh hưởng đến ARTEX.
- Báo cáo rằng “ARTEX có thể được dùng để tấn công hệ thống” khi người dùng có ủy quyền hợp lệ — đó là bản chất của công cụ kiểm thử xâm nhập, không phải lỗ hổng.
- Thiếu header hoặc cấu hình gia cố bảo mật nhưng không có tác động bảo mật cụ thể.

## Cam kết bảo vệ người nghiên cứu thiện chí

Chúng tôi hoan nghênh hoạt động nghiên cứu bảo mật có đạo đức. Nếu bạn tuân thủ chính sách này và chỉ kiểm thử trong phạm vi được ủy quyền, chúng tôi sẽ không khởi kiện đối với hoạt động nghiên cứu thiện chí. Điều này không miễn trừ việc tuân thủ pháp luật hiện hành tại nơi bạn sinh sống.

## Chính sách công bố

- Không công bố công khai chi tiết lỗ hổng trước khi có bản sửa lỗi hoặc trước khi kết thúc thời hạn công bố phối hợp.
- Không công bố PoC công khai nếu chưa được người duy trì đồng ý.
- Nếu không nhận được phản hồi trong khoảng thời gian hợp lý, vui lòng liên hệ lại qua kênh nêu trên trước khi công bố.

Cảm ơn bạn đã góp phần giúp ARTEX an toàn hơn.

## Xoay vòng khóa và khởi động theo cơ chế từ chối khi lỗi

- **Khởi động theo cơ chế từ chối khi lỗi**: Khi khởi động, ARTEX siết quyền thư mục khóa thành `0700`
  (khắc phục trường hợp bind mount từ máy chủ che khuất quyền `0700` của image), xác minh bằng
  `IsolationSelfTest` rằng UID thực thi không thể đọc `keys/`, `jwt.key`, `secret.key` và `config.json`,
  đồng thời từ chối khởi động nếu kiểm tra cô lập thất bại, trừ khi đặt rõ `ARTEX_ALLOW_UNISOLATED=1`.
- **Xoay vòng bí mật**: Dùng `scripts/rotate-secrets.sh` (xem `docs/OPS.md`) để
  xoay vòng nguyên tử `jwt.key` và `secret.key`, mã hóa lại mọi bí mật trong cơ sở dữ liệu
  trong một giao dịch và vô hiệu hóa tất cả phiên JWT đang hoạt động.
