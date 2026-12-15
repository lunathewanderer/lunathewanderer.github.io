---
title: "WannaGame Freshman 2026"
description: "「月が綺麗ですね」"
draft: false
date: 2026-12-12T18:53:00.000Z
tags:
  - Endpoint Forensics
categories:
  - Writeup
lastmod: 2026-12-15T16:18:21.864Z
cover: /images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/emilia-scale2-1795443901781-2c6fe3.jpg
banner: /images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/emilia-scale2-1795443901781-2c6fe3.jpg
---

> Giải này mình đánh cùng với team mình UIT-AncungbaTuyet <3 Cá nhân mình trong giải solve được 2 bài Forensics (1 First Blood) và 1 bài Misc (First Blood). Writeups này sẽ bao gồm:
> - **Forensics:**
>   - Log Log Log (First Blood)
>   - Suspicious Transfer
>   - Classified Document (sau giải)
>   - waiter!!! waiter!!! there's a horse in my soup!!! (sau giải)
>   - Whisper (sau giải)
>   - Recruitment (sau giải)
>   - Corn2Click (sau giải)
> - **Misc:**
>   - Welcome to the Rice Field (First Blood)
>   - is_this_a_crypto_chall? (sau giải, cùng với team của mình)

# Forensics
## Log Log Log
- Author: Ketsosad
- Category: Forensics

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797324329297-782568.png)

Mình may mắn được first blood cho challenge này hehe :D. Bài thuộc dạng Q&A, cho mình `audit.txt` và một vài câu hỏi về nó.

**Question 1: What was the source IP address of the successful SSH login?**

![image-2](/images/posts/wannagame-freshman-2026/screenshot-0903acc8-fbfc-4a53-a4d5-eccdb97714a5.png)

Mình có thể thấy successful SSH login từ IP address `10.81.3.1` (sau 2 lần fail)

> `Ans: 10.81.3.1`

**Question 2: Which user account successfully login via SSH?**

Cũng tại thời điểm successful SSH login ở câu 1, mình có thể thấy `acct=ubuntu` cho biết tên của tài khoản người dùng

> `Ans: ubuntu`

**Question 3: What full URL was passed to the wget command?**

Mình đơn giản là search từ khóa `wget` và có thể thấy rằng URL đã được passed vào command `wget`.

![image](/images/posts/wannagame-freshman-2026/screenshot-9b0fdad2-4bbb-4a0e-9c8f-3750ab8b7a8d.png)

> `Ans: http://172.22.85.56:8000/r4ns0m.py`

**Question 4: A malicious Python script was executed. What was the PID of the process that ran it?**

Lướt xuống một chút và mình thấy cái script đã được chạy (command `python3`)

![image-3](/images/posts/wannagame-freshman-2026/screenshot-6b8f61eb-e70b-4b4c-bc6a-3bbab35ada47.png)

PID của process này là 6192.

> `Ans: 6192`

**Question 5: A file on Desktop was renamed. What were its original and new filenames?**

![image-4](/images/posts/wannagame-freshman-2026/screenshot-fac26060-f0de-4eb7-a7aa-0fe31f683f8f.png)

File lúc này đã được mã hóa và thêm hậu tố `.locked`, khá là điển hình khi bị dính ransomware (malicious script có tên là "ransom.py").

> `Ans: baitapvenha.txt,baitapvenha.txt.locked`

**Question 6: The Python process created another file on the Desktop. What was the filename?**

![image-5](/images/posts/wannagame-freshman-2026/screenshot-25ff5196-39f8-4367-9348-1ab9bd3cedd9.png)

Sau khi mã hóa file `baitapvenha.txt` thì bước tiếp theo là để lại note đòi tiền chuộc và attacker đã tạo file `duahettienday.txt`

> `Ans: duahettienday.txt`

Trả lời hết 6 câu hỏi là lụm lúa :>

![image-6](/images/posts/wannagame-freshman-2026/screenshot-8d87cc74-3fc5-44e8-a5e7-2ac129559a34.png)

## Suspicious Transfer
- Author: NG_Bao
- Category: Forensics

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797324372957-09c553.png)

Challenge cho mình một file `.pcap`

![image-1](/images/posts/wannagame-freshman-2026/screenshot-955df20a-33b9-443b-b8d6-7ce62d641516.png)

Filter theo HTTP thì thấy trong traffic có `Secret.png` nên mình export ảnh đó.

![image-7](/images/posts/wannagame-freshman-2026/screenshot-70f44688-0948-4165-921d-c0aad9d339a3.png)

Nhưng mà ảnh bị corrupted.

![image-8](/images/posts/wannagame-freshman-2026/screenshot-9ffaf2c7-1d0e-4904-81f1-14a199fc3158.png)

Mình mở ảnh trong Hex Editor thì thấy chunk IHDR bị sai, sửa lại cho đúng, và ta có flag.

![image-9](/images/posts/wannagame-freshman-2026/screenshot-ab1b7ef7-0d08-4813-ab8e-7e7fac4f94f6.png)

![image-10](/images/posts/wannagame-freshman-2026/screenshot-55da2cbd-6408-4170-abe1-b2ac396937a7.png)

![hello](/images/posts/wannagame-freshman-2026/screenshot-1e801bf7-06a2-414b-a0d7-69ddde259bca.png)

## Classified Document
- Author: NG_Bao
- Category: Forensics

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797324393148-3f0ffb.png)

Bài này mình làm được sau giải nhờ một vài gợi ý của bạn đã giải bài này :<

Bài này cho chúng ta một file `memory.dmp`. Đầu tiên chúng ta sẽ quét để xem các files hiện có với `vol -f memory.dmp windows.filescan`

![image-11](/images/posts/wannagame-freshman-2026/screenshot-a9dda0bb-bb21-49f7-8a5c-e621aa8f6adc.png)

Ta thấy có một file `.rar` lạ trong `/Downloads`. Trích xuất nó với `vol -f memory.dmp windows.dumpfiles --virtaddr 0xd902a03613a0`

Trong file RAR, chúng ta có `flag.txt` nhưng nó cần mật khẩu, cùng với dòng gợi ý "You need "DB Browser for SQLite" to solve this challenge."

![image](/images/posts/wannagame-freshman-2026/screenshot-19fd9d97-ba9e-4f4e-8e65-3850168bc834.png)

![image](/images/posts/wannagame-freshman-2026/screenshot-d4c4eccc-4484-4cee-a05f-7249dd52d049.png)

Và đề bài có nhắc đến "The password is shared via a website", nên chúng ta sẽ cần sử dụng DB Browser for SQLite để tra lịch sử tìm kiếm trong file database.

Khi xem các process bằng `windows.pstree` ta có thể thấy người dùng đã dùng trình duyệt Microsoft Edge.

![image-13](/images/posts/wannagame-freshman-2026/screenshot-77316a5f-2536-42ed-ad69-d563c626505c.png)

Tìm kiếm trên mạng, ta có được vị trí của file `History` của trình duyệt Edge.

![image-14](/images/posts/wannagame-freshman-2026/screenshot-b0aebd05-e82e-4903-8597-b25d0aed47d9.png)

`vol -f memory.dmp windows.filescan | grep "History"`

![image-15](/images/posts/wannagame-freshman-2026/screenshot-48166fc2-9bc7-45fe-8948-f42489deba55.png)

`vol -f memory.dmp windows.dumpfiles --virtaddr 0xd9029f1a7d70` để trích xuất file database lịch sử tìm kiếm.

![image-16](/images/posts/wannagame-freshman-2026/screenshot-5a1c930e-9152-4ba1-b6a3-f23134e8d0f5.png)

Giữa lịch sử tìm kiếm ta thấy một link pastebin.

![image-17](/images/posts/wannagame-freshman-2026/screenshot-b1a7cd4e-99c4-4c7c-8b98-039a757d4b4a.png)

Đây chính là password của `flag.txt`.

![image-18](/images/posts/wannagame-freshman-2026/screenshot-168d909d-ff35-497d-abdf-f6c26934d4f4.png)

## waiter!!! waiter!!! there's a horse in my soup!!!
- Author: Devobass
- Category: Forensics

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797324418559-38a3c9.png)

Mình làm bài này sau giải. Mình thấy bài này khá giống bài Free Minecrap hồi training nhưng mà mình quá ngốc nên mình đã không làm được trong giải :( (sorry devobass)

Đề cho một file `.pcap` và artifact về một Linux filesystem. Lướt qua file `.pcap` thì có thể thấy HTTP traffic có một vài uploads.

![image](/images/posts/wannagame-freshman-2026/screenshot-7daf9d0a-928c-49e8-8790-2c34e3bb2cc3.png)

Export thử các files đó để inspect thì ta thấy `tmp/revshell.sh` được uploaded (vào máy của victim, bởi hacker) với nội dung như sau

![image](/images/posts/wannagame-freshman-2026/screenshot-7fb96a81-65dc-4fa6-b188-203d7fd8cabe.png)

Trong giải thì mình đã nhầm về chức năng của cái script này nên không progress được. Script này thật ra được dùng để decrypt `msg` (ở đây là command) của hacker bằng cách đưa nó lần lượt qua base64 và aes-128-ecb (với key là md5 của `helloguysitsmehorsehorse`, và aes-ecb không cần iv). Sau đó thì command được chạy và response được encrypted để gửi lại cho máy hacker. Reverse shell này đã bị xóa đi, nhưng mình đã nắm được logic và có thể vận dụng nó để tái hiện decryption của `msg`. 

Nhưng mà `msg` nằm ở đâu? Author có gợi ý là: "Can you recover the reverse shell traffic somehow and know what the hacker ran on the system?" Ta tiếp tục inspect các files được uploaded ở HTTP traffic thì có thấy đoạn này.

![image](/images/posts/wannagame-freshman-2026/screenshot-428c064a-7a67-4874-a9d1-2f95dc363f09.png)

Ta thấy có một cronjob được tạo, `ncat` kết nối với port 9999. Và `ncat` thường dùng với TCP, và đúng là có rất nhiều TCP traffic tới port 9999.

![image](/images/posts/wannagame-freshman-2026/screenshot-3bb4dfca-5f38-4db8-b4fc-b22b8a459a24.png)

Khi follow TCP stream thì mình có thấy rất nhiều đoạn base64 khá sus. Đây thực ra chính là dữ liệu được mã hóa send từ máy attacker, được giải mã bằng revshell để command được pass vào, sau đó mã hóa lại response và gửi lại về máy của hacker.

![image](/images/posts/wannagame-freshman-2026/screenshot-c94df5b8-e026-43f4-8675-db48949090e9.png)

Tuy nhiên vì lúc đó mình không hiểu đúng logic nên mình cũng chỉ đơn thuần base64 decode thôi thì không ra kết quả gì. Sau khi apply thêm AES Decrypt thì mình mới recover được các fragment của các `msg`. Lưu ý, From Base64 trả lại giá trị Raw nên input của AES Decrypt cũng phải là Raw.

![image](/images/posts/wannagame-freshman-2026/screenshot-80f54f69-3268-4248-931e-0dc6a7660a58.png)

Tiếp tục follow TCP stream và inspect các đoạn `msg`, mình thấy ở stream 9 có đoạn script như sau:

![image](/images/posts/wannagame-freshman-2026/screenshot-ec520666-9380-41ac-bf53-7f0c0b4c35fd.png)

Đây chính là logic để decrypt `flag.txt.enc`. Vẫn dùng aes-128-ecb, nhưng lần này key là md5 của `"$USER"|"$(hostname)"|"toiyeuphunu"`

Ở TCP stream 4 (ảnh trên) decode `msg` được command từ client là `whoami` và respond từ server là `root`, nên user ở đây là `root`.

Và khi Google thì biết được hostname trong Linux filesystem có thể tìm thấy ở `/etc/hostname`

![image](/images/posts/wannagame-freshman-2026/screenshot-da5fdde4-9eb0-404a-9f3d-c36faab1ce3a.png)

![image](/images/posts/wannagame-freshman-2026/screenshot-377e4197-fe4f-4958-ad19-b9fd84da46b2.png)

Từ đó, ta tính được key của `flag.txt.enc`

![image](/images/posts/wannagame-freshman-2026/screenshot-db28e743-ec25-4008-90c1-ef0ffd028a17.png)

`flag.txt.enc` nằm ở `/root`, và apply AES Decrypt sử dụng key mới tính được, ta có flag.

![image](/images/posts/wannagame-freshman-2026/screenshot-d67ab79c-01a7-4d9c-927a-36cf856cffdd.png)

## Whisper
- Author: iris
- Category: Forensics

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797325062712-4ad8e6.png)

*I may have solved this challenge in an unintended way*
- The challenge says powershell.dmp is a dump of one PowerShell process. `file` confirms that `powershell.dmp` is a Windows minidump, so Volatility’s `windows.pslist`, `windows.cmdline`, or `windows.netscan` won’t work on it (those plugins need Windows kernel memory).
- Therefore, I tried to inspect the file with `strings`, with the flag `-e l` which picks up the UTF-16LE text common in Windows process memory.
- In the challenge, just `grep "W1{"` is more than enough. `strings -a -n 8 powershell.dmp > strings-ascii.txt` and `strings -a -e l -n 8 powershell.dmp > strings-utf16le.txt` can also be used to read the whole dump for deeper analysis.
![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797325285502-455feb.png)

*I asked the author afterwards about my solution and...*

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797346441919-2a7a69.png)

## Recruitment
- Author: iris
- Category: Forensics

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797325399823-ad3bc5.png)

Đối với mình thì bài này rất là khó. Rất bất ngờ là có bạn làm được bài này trong giải, và sau giải thì mình cũng nhờ bạn đó gợi ý để làm lại bài này hihi.

Mình nhận được file `python.exe.dmp` cùng với `Artifact` như sau:
```text
root/root/Users/Public
├── Desktop/
│   └── Application.eml
├── Importance/
    ├── note.txt
    └── flag.txt.enc
    └── (more .enc files...)
```

Khi bật file Outlook `.eml` lên thì ta thấy đó là một mail xin việc cùng với file `CV.doc` - "hồ sơ" của "ứng viên".

> Bạn nên đọc kỹ đề bài (đừng như mình huhu). Trong bối cảnh đề bài, file `.doc` này chính là malware, cụ thể hơn là "Macro malware". Khi nhấn "Enable Content" trong file `.doc` này, file sẽ thực thi mã độc giấu ở macro trong background.
>
> **References:**
> - https://support.microsoft.com/en-us/office/add-ins/protect-yourself-from-macro-viruses
> - https://learn.microsoft.com/vi-vn/defender-endpoint/malware/macro-malware
> - https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked

Anyhow, thử đưa file đó lên VirusTotal để phân tích, xác nhận rằng malware được giấu trong macro.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797348993464-44feed.png)

`Contacted URLs` có 2 link Github khá sus, mình sẽ đề cập lại nó sau.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797349054374-e60543.png)

Ngoài ra ta cũng có thể thấy family của nó, cụ thể là `downloader.heur2/w97m`, bạn có thể tìm hiểu thêm.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797349495801-4b2ce9.png)

Sau khi đã xác định được loại malware, cùng với việc tìm kiếm trên mạng, ta thấy có một tool để phân tích macro malware, đó chính là `olevba` thuộc thư viện `oletools`: https://github.com/decalage2/oletools/wiki/olevba

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797349840130-e3bcdd.png)

Virus trong macro này thực chất là một downloader, tải script từ đường link Github mà mình đã xác định khi nãy. Mình truy cập đường dẫn đó để tiếp tục xem script:

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350076763-148fa8.png)

Script đã bị obfuscated, nhưng nhìn có vẻ là Base64.

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350211194-5b83ba.png)

Hmm... apply thêm mask "Remove null bytes", ta có:

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350293855-ecdb78.png)

Script này dẫn tiếp tới một đường link khác (cũng đã nằm trong phân tích ở VirusTotal):

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350387939-4756c3.png)
![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350405911-c473a9.png)

Đây chính là script để lock các file trong `/Importance`, trong đó có `flag.txt` (và để lại ransom note)

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350574885-b5970c.png)

Do đó, ta có `KEY` của hàm XOR mã hóa file:

`C49850C3B68FB25F6B92AD414FA099A4E237AB30BCA0D0A61983699710008622`

Và mình dùng nó để reverse `flag.txt.enc`

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797350636655-bade0c.png)

## Corn2Click
- Author: devobass
- Category: Forensics
![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797325434077-3df28e.png)

# Misc

## Welcome to the Rice Field
- Author: yuwkaa
- Category: Misc

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797325451682-395962.png)

Bài này đơn giản là đánh cờ với bot. Một vài lần đầu đánh thì chưa hiểu luật cờ nên thua mãi, nhưng đọc kỹ xong rồi thì sẽ thắng rất dễ dàng. Và bài này mình cũng được First Blood :)

Tóm tắt luật chơi:
- Mỗi ô đất sẽ có số. Chiếm được một ô đất sẽ có điểm tương ứng với số đó
- Ngoài ra cũng sẽ có những ô nước, không thể chiếm. Những ô đất chiếm được sẽ được cộng điểm dựa trên số ô nước liền kề.
- Khi chiếm một ô đất, những ô đất bên cạnh nó sẽ biến mất. 2 người chơi thay phiên nhau, mỗi lần chiếm một ô đất và cộng điểm tương ứng. Khi hết ô đất, ai có điểm cao hơn là người chiến thắng.
- Người chơi sẽ là người chơi sau, nhưng mình cũng sẽ có 3 phép bổ trợ. Trận mình thắng mình chỉ dùng 2 trong 3 phép bổ trợ là đủ rồi.

Cách để thắng:
- Vì mỗi ô số sẽ có đánh số điểm mình nhận được, và số điểm cộng dựa trên số nước liền kề nên mình sẽ thấy được tổng điểm của mỗi ô mình có thể chọn. Đơn giản là chọn ô có số điểm cao nhất cho mỗi lượt chọn thôi.
- Lựa thời điểm thích hợp để dùng phép bổ trợ. Mình nghĩ có 2 phép bổ trợ nên dùng và 1 cái không nên dùng (vì nó tốn lượt). Trong 2 cái nên dùng, một cái sẽ cộng điểm cho mình dựa trên 1 ô của đối thủ và bỏ lượt, nên bạn chỉ cần nhớ một ô của bot có số điểm cao nhất và đợi gần cuối game (khi đó các ô còn lại có điểm khá thấp vì các ô điểm cao đã được chọn hết rồi) để kích hoạt và được 1 lượt điểm cao. Cái còn lại không mất lượt là tạo một ô nước, mình có thể dùng ngay vào ô liền kề để cộng thêm điểm của mình vào lượt đánh đó.
- Không nên dùng phép bổ trợ cộng điểm vào một ô đất và bỏ lượt bởi vì khi cộng xong mình mất lượt thì con bot cũng sẽ ăn luôn ô đó thôi à.
- Với các cách tối ưu điểm như vậy thì người chơi sẽ thắng game với tỉ lệ hơn 80% (và được flag).

## is_this_a_crypto_chall?
- Author: VuiVe
- Category: Misc

![image](/images/posts/cyberdefenders-labs-endpoint-forensics-2a10be/image-1797325482674-e8c1ef.png)

Bài này minh làm cùng với team của mình. *(i love UIT-AncungbaTuyet <3)* Challenge cho mình một file `6d616769635f6279746573.zip`. Mình extract file thì được `jpgpngjpeg.png`. 

![jpgpngjpeg](/images/posts/wannagame-freshman-2026/screenshot-34d90bf0-4332-4cae-90d9-ca36feef6853.png)

Inspect metadata của ảnh thì thấy không có gì hot.

![image](/images/posts/wannagame-freshman-2026/screenshot-7e8e214c-a29a-4289-af65-1ae0aac8a136.png)

Tên file `.zip` có vẻ là một chuỗi hex, và ta có gợi ý của author là hex to text.

![image](/images/posts/wannagame-freshman-2026/screenshot-6e6903c0-32d3-49f5-9e36-466e11b54eca.png)

Ta được "magic_bytes". Thử inspect metadata của file ZIP luôn

![image](/images/posts/wannagame-freshman-2026/screenshot-880c1853-381f-4f79-85bb-9658164954a1.png)

![image](/images/posts/wannagame-freshman-2026/screenshot-11eb92b8-32e1-4fe6-9779-4207f4978347.png)

File ZIP này thật ra là một file PNG nên ta đổi đuôi file thử. Ta được một file nhìn khá tương tự.

![6d616769635f6279746573](/images/posts/wannagame-freshman-2026/screenshot-34b651db-ebf6-4428-915a-3dd18e90c881.png)

Cả 2 ảnh đều là ảnh RGBA và các điểm ảnh có vẻ bị lộn xộn. Đoạn này thì bạn `lun` team mình bảo là có idea là XOR 2 ảnh lại với nhau. Vì 2 ảnh này là RGBA nên ta chỉ XOR các kênh màu RGB, nếu để cả 2 ảnh RGBA XOR với nhau thì `A ^ A = 0` và ảnh sẽ bị mất màu. Script solve của `lun`:

```py
from PIL import Image

anhzip = Image.open("anhzip.png").convert("RGB")
jpgpngjpeg = Image.open("jpgpngjpeg.png").convert("RGB")

xor_bytes = bytes(a ^ b for a, b in zip(anhzip.tobytes(), jpgpngjpeg.tobytes()))

Image.frombytes(
    mode="RGB",
    size=anhzip.size,
    data=xor_bytes
).save("key.png")
```

![hello](/images/posts/wannagame-freshman-2026/screenshot-f9e63a34-afe8-455d-bd3d-1367806b9bcc.png)