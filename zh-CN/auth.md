<div align="center">

# Plan 9 中的安全机制

*Russ Cox, MIT LCS*\
*Eric Grosse, Bell Labs*\
*Rob Pike, Bell Labs*\
*Dave Presotto, Avaya Labs and Bell Labs*\
*Sean Quinlan, Bell Labs*

<samp>{rsc,ehg,rob,presotto,seanq}<span>@</span>plan9.bell-labs.com</samp>

</div>

<br>

<p align="center"><i>摘要</i></p>

Plan 9™ 操作系统的安全架构近期经过重新设计，以解决若干技术缺陷。这次重新设计也为提升系统安全使用时的便捷性提供了契机。由此，Plan 9 在两个通常难以兼得的方面取得了进步：它变得更安全，*而且*更易用。

新架构的核心组件是一个每用户独立运行的代理程序，名为 `factotum`。`factotum` 安全地保管用户密钥的副本，并代表用户与网络中的各类安全服务协商认证协议。将安全代码集中到单个程序中具有多项优势，包括：便于更新或修复存在缺陷的安全软件与协议；允许安全服务以更低的权限级别运行；统一管理所有服务的密钥；以及有机会提供单点登录，甚至支持未作修改的遗留应用程序。`factotum` 采用了一种不寻常的架构：它被实现为一个 Plan 9 文件服务器。

<br>

## 1. 引言

安全计算系统面临两大挑战：第一，它们必须采用难以设计且难以证明正确性的复杂技术；第二，它们必须易于普通人使用。易用性问题有时会被忽视，但它至关重要：如果较弱但易用的安全机制更可能被实际使用，它往往比强大但难用的安全机制更加有效。人们出门时会锁上家门，尽管心里很清楚窃贼有能力撬锁（甚至绕开大门）；但几乎没有人愿意承受在家门口装一扇银行金库门的成本与不便，即便那可能会降低被盗的概率。与此相关的是，用户需要一个清晰的模型来理解安全机制如何运作（即使不必理解其具体实现原理），才能将其用好；例如，Web 浏览器上那枚清晰明了的锁形图标，其易用性会被安装 X.509 证书时令人困惑且通常不安全的步骤所抵消。

Plan 9 操作系统 \[Pike95\] 的安全架构近期经过重新设计，旨在使其既更安全又更易用。我们所说的*安全*包含三层含义：第一，对用户和服务进行认证；第二，安全地处理、部署和使用密钥及其他秘密信息；第三，使用加密和完整性校验来保护通信免遭窥探。

Plan 9 旧的安全架构存在几个与其他操作系统共有的工程问题。首先，它的安全域概念不够完善。一旦用户提供密码以连接到本地文件存储，系统就要求使用同一个密码来访问所有其他文件存储。也就是说，系统将所有网络服务都视为属于同一个安全域。

其次，认证中使用的算法和协议本质上复杂且难以写对，但它们却被编译进了各种应用程序、内核模块和文件服务器之中。对安全协议的任何更改或修复，都要求重新编译（或至少重新链接）并重启所有使用该协议的组件。

第三，构成 Plan 9 系统核心的文件传输协议 9P \[Pike93\] 在设计时就将认证协议嵌入了自身之中。这意味着修复或更换 9P 所使用的认证机制需要对系统进行深层改动。如果有人找到了破解该协议的方法，整个系统就会门户大开且极难修复。

这些问题以及其他一些较小的问题，再加上我们希望在系统中更广泛地使用加密，促使我们重新思考 Plan 9 的整个安全架构。

新架构的核心是一个名为 `factotum` 的代理程序，它负责管理用户的密钥，并协商与系统服务及应用程序之间的所有安全交互。就像一位持有主人钥匙副本、值得信赖的助手一样，`factotum` 承担了所有的安全与认证协商工作。程序不再需要将密码学代码编译进自身；相反，它们与各自代表密码学交换中不同实体（例如安全服务的用户与服务器）的 `factotum` 代理进行通信。如果需要新增、删除或修改某个安全协议，只需更新 `factotum`，所有系统服务即可保持安全。

在 `factotum` 的基础上，我们修改了系统中的安全服务，将用户认证代码迁移进 `factotum`；使认证成为文件服务器协议中可分离的组件；部署了新的安全协议；设计了一个名为 `secstore` 的安全文件存储，以保护我们的密钥并使其在需要时易于获取；设计了一个新的内核模块，以透明地支持传输层安全（TLS）\[RFC2246\]；并开始对系统内的所有通信进行加密。总体架构如图 1a 所示。

<p align="center">
<img src="../figures/auth-fig-1.png" alt="图 1" width="36%">
</p>

图 1a：安全架构的组件。每个方框（通常）代表一台独立的机器；每个椭圆代表一个进程。标注为 $`F_{X}`$ 的椭圆是 `factotum` 进程；标注为 $`P_{X}`$ 的椭圆是分布式程序的各个部分与代理。认证服务器是多个存放用户安全信息的存储库之一，`factotum` 进程会按需查询它。`Secstore` 是一个用于存放密钥等私有信息的共享资源；`factotum` 在引导过程中会替用户查询它。

安全协议和算法已经得到充分研究，通常并不是系统安全中最薄弱的环节。在实践中，大多数安全问题源自存在缺陷的服务器、令人困惑的软件或管理疏忽。我们所要解决的正是这些实际问题。尽管本文会描述我们所使用的算法和协议，但这主要是为了使论述更加具体。我们的主要意图是展示一种构建在小型可信代码库之上的简单安全架构——它易于验证（无论通过人工还是自动方式）、易于理解，也易于使用。

尽管这是一种主观评价，但我们相信自己已经实现了易用性的目标。至于安全性提升的目标，我们计划将当前私有的计算环境迁移到企业防火墙之外的互联网上，这正是我们对自身成果的信心所在。本文其余部分将阐释这一架构及其使用方式，以说明为什么一个容易安全使用的系统，同时也足以安全地运行在开放网络中。

## 2. 安全代理

重新设计 Plan 9 安全基础设施的主要原因之一，是将认证方法同时从应用程序和内核中剥离出来。密码学代码既庞大又错综复杂，因此应当将其封装为一个独立组件，以便在不改动甚至不重新链接依赖它的应用程序和服务的情况下对其进行修复或修改。如果某个安全协议被攻破，应该能够极其轻松地即时修复、禁用或替换它。同样地，多个程序也应该能够复用同一个安全协议，而不必将该协议嵌入每个程序中。

一些系统使用动态链接库（DLL）来解决这些配置问题。这种做法的问题在于，它把安全代码留在了与调用程序相同的地址空间中。因此，程序与 DLL 之间的交互可能会无意或有意地破坏接口契约，从而削弱安全性。此外，使用库来实现安全服务的程序必须以提供该服务所需的权限级别运行；而将安全功能分离到一个独立的程序中，就可以让这些服务以更低的权限级别运行，从而把特权代码隔离到单个更值得信赖的组件中。

借鉴 SSH 代理 \[Ylon96\] 的做法，我们为每个用户提供一个代理进程，负责保管并使用用户的密钥。这个代理程序被称为 `factotum`，因为它酷似谚语中那位因掌握主人全部财产的钥匙而能代主人行事的管家。`factotum` 必须确保密钥保密，并仅在符合主人利益的情况下使用它们。后文我们将讨论对内核所做的几项改动，以降低 `factotum` 无意间泄露信息的可能性。

与大多数 Plan 9 服务一样，`factotum` 被实现为一个文件服务器。按惯例，它挂载在 `/mnt/factotum` 目录下，它在那里提供的文件类似于虚拟设备，用于访问和控制 `factotum` 的各项服务。接下来的几个小节将介绍 `factotum` 的设计，以及它如何与 Plan 9 的其他部分协作来提供安全服务。

### 2.1. 登录

为了让后面的讨论更加具体，我们先通过两个示例展示 Plan 9 安全架构在用户看来是什么样子。两个示例都涉及用户 `gre` 在本地机器启动后登录的过程。该用户可能拥有也可能没有用来存放其全部密钥的安全存储。如果有，`factotum` 会提示用户输入安全存储的密码并从中获取密钥，仅在存储中找不到某把密钥时才单独提示。否则，`factotum` 就必须逐一提示用户输入每把密钥。

在下列终端记录中，*\\n* 表示为采用默认响应而输入的字面换行符。用户输入以斜体显示，过长的行经折行并缩进以适应排版。

第一个示例展示用户在没有安全存储辅助的情况下登录。首先，`factotum` 提示输入本地内核要使用的用户名：

<pre>
user[none]: <i>gre</i>
</pre>

（默认响应显示在方括号中。）随后内核开始访问本地资源，并通过 `factotum` 请求相应的用户名/密码对：

<pre>
!Adding key: dom=cs.bell-labs.com
    proto=p9sk1
user[gre]: <i>\n</i>
password: <i>****</i>
</pre>

现在用户已登录到本地系统，随后邮件客户端启动：

<pre>
!Adding key: proto=apop
    server=plan9.bell-labs.com
user[gre]: <i>\n</i>
password: <i>****</i>
</pre>

所有提示均由 `factotum` 完成，正在启动的应用程序甚至不会接触到密钥。请注意，当前请求的是哪一把密钥始终一目了然。

现在再看同一个登录过程，只不过这次 `gre` 拥有安全存储账户：

<pre>
user[none]: <i>gre</i>
secstore password: <i>*********</i>
STA PIN+SecurID: <i>*********</i>
</pre>

此后 `gre` 就不会再听到 `factotum` 的提示了，除非他试图连接一个在安全存储中没有保存密钥的系统。

### 2.2. factotum

每台运行 Plan 9 的计算机都有一个用户 ID，拥有该系统上的所有资源——调度器、本地磁盘、网络接口等。该用户被称为*主机所有者*（host owner），是 Plan 9 中与 Unix `root` 账户最接近的概念（尽管它的权限要弱得多；正如其名所示，主机所有者并没有特殊权力，它只是一个恰好拥有本地机器资源的普通用户）。在称为终端的单用户系统上，主机所有者就是终端用户的 ID。像 CPU 服务器这样的共享服务器，通常有一个在初始时拥有所有资源的伪用户。引导时，Plan 9 内核会启动一个以主机所有者身份运行的 `factotum`，因此它拥有主机所有者的权限。

新进程以创建它的进程的同一用户身份运行。当一个进程必须切换为新用户的身份时——例如在共享 CPU 服务器上提供登录 shell——它需要向主机所有者的 `factotum` 证明自己获得了这样做的授权。这是通过与 `factotum` 运行一个认证协议来完成的，以证明该进程能够访问只有新用户才应拥有的秘密信息。例如，考虑图 1a 中的部署。如果终端上的用户想要使用 Plan 9 的 `cpu` 服务 \[Pike93\] 登录到 CPU 服务器，那么 $`P_{T}`$ 可能是 `cpu` 客户端程序，$`P_{C}`$ 则是 `cpu` 服务器。$`P_{C}`$ 和 $`P_{T}`$ 都不需要了解认证的细节。它们确实需要在两个 `factotum` 之间来回中继消息，但这只是一个通用功能，完全不需要知道消息内容，也无法从中提取秘密。$`P_{T}`$ 会建立一条到 $`P_{C}`$ 的网络连接，然后 $`P_{T}`$ 与 $`P_{C}`$ 在用户拥有的 `factotum`（$`F_{T}`$）与 CPU 服务器拥有的 `factotum`（$`F_{C}`$）之间转发消息，直到建立双向认证。后文各节将介绍 `factotum` 与应用程序之间的 RPC，以及用于支持代理操作的库函数。

内核在执行认证时始终只使用以主机所有者身份运行的单个本地 `factotum` 实例，但普通用户也可以启动其他 `factotum` 代理。事实上，代表用户的 `factotum` 甚至不必与客户端运行在同一台机器上。例如，CPU 服务器上的用户可以通过标准的 Plan 9 操作，轻松地将自己在服务器上的私有文件命名空间中的 `/mnt/factotum` 替换为指向终端上正在运行的 `factotum` 的连接。（常规的文件系统权限会阻止入侵者恶意篡改。）这使得 CPU 服务器上的安全操作能够透明地由用户自己的 `factotum` 来验证，从而使秘密信息永远不必离开用户的终端。SSH 代理 \[Ylon96\] 通过特殊的 SSH 协议消息实现了类似功能，但将我们的代理做成文件系统有一个优势：访问远程代理不需要任何新机制，远程文件访问就足够了。

在 `factotum` 内部，每个协议都被实现为具有通用接口的状态机，因此协议本质上是可插拔模块，易于添加、修改或删除。向 `factotum` 写入一条消息以及从中读取一条消息各需要一次独立的 RPC，并导致一次状态转换。因此，`factotum` 在每次 RPC 上都会运行至完成，绝不会在任何认证过程中阻塞等待输入。此外，同时进行的认证数量仅受限于我们愿意为表示状态机而分配的内存大小。

认证协议仅在 `factotum` 内部实现，但添加和删除协议确实需要重新链接该二进制文件，因此需要重启 `factotum` 进程（但无需重启其他任何进程），以便使用新的或修复后的协议。

撰写本文时，`factotum` 包含了用于 Plan 9 共享密钥协议（p9sk1）、SSH 的 RSA 认证、明文密码、APOP、CRAM、PPP 的 CHAP、Microsoft PPP 的 MSCHAP 以及 VNC 质询/响应的认证模块。

### 2.3. 本地能力令牌

内核管理着一个能力令牌（capability）系统，用于授权 `factotum` 允许另一个进程更改其用户 ID。一个内核设备驱动程序实现了两个文件：`/dev/caphash` 和 `/dev/capuse`。只写文件 `/dev/caphash` 只能由主机所有者打开，而且只能打开一次。`factotum` 在引导后会立即打开这个文件。

使用这两个文件时，`factotum` 会创建一个形如 <code><i>userid1</i>@<i>userid2</i>@<i>random-string</i></code> 的字符串，使用 SHA1 HMAC 以 *random-string* 作为密钥对 <code><i>userid1</i>@<i>userid2</i></code> 计算哈希，并将该哈希写入 `/dev/caphash`。随后，`factotum` 将原始字符串传递给同一台机器上以用户 *userid1* 身份运行的另一个进程，后者将该字符串写入 `/dev/capuse`。内核会对该字符串计算哈希，并在其列表中查找匹配的哈希。如果找到，写入进程的用户 ID 就会从 *userid1* 改为 *userid2*。该能力令牌一旦被使用，或者超时过期，内核就会将其丢弃。

这些能力令牌仅对创建它们的机器本地有效。因此，一台机器上运行的 `factotum` 不能把能力令牌传递给另一台机器上的进程并指望它们生效。

### 2.4. 密钥

我们将*密钥*一词定义为不仅包含一个秘密，还包含对该秘密使用上下文的描述：它所适用的协议、服务器、用户等等。也就是说，密钥是秘密信息与描述信息的组合，用于认证收发信息各方的身份。任何一次认证所使用的密钥集合，既取决于协议本身，也取决于请求认证的程序所传入的参数。

借鉴了将安全信息表示为文本 S 表达式的 SDSI \[RiLa\] 的思路，Plan 9 中的密钥以纯 UTF-8 文本表示。文本易于用户理解和操作。相比之下，二进制或其他晦涩格式实际上可能会降低整体安全性。二进制格式难以让用户检查，只能通过大多数用户并不了解的专用工具来解析。例如，极少有人知道或理解自己的 X.509 证书里面装了什么，大多数人甚至不知道去系统的哪里找它们。因此，他们完全不知道自己正在信任什么、为什么要信任，也无力改变自己的信任关系。集中存储和管理的文本密钥则更易于使用，也更安全。

Plan 9 历来将数据库表示为属性/值对，因为它们是选择和投影操作的良好基础。因此，`factotum` 以 <code><i>attribute</i>=<i>value</i></code> 的格式表示密钥，其中 *attribute* 是一个标识符（可能带有单字符前缀），*value* 是任意加引号的字符串。各属性/值对之间以空白字符分隔。例如，一把 Plan 9 密钥和一把 APOP 密钥可能如下所示：

```
dom=bell-labs.com proto=p9sk1 user=gre
	!password='don''t tell'
proto=apop server=x.y.com user=gre
	!password='open sesame'
```

如果值为空，或者包含空白字符或单引号，就必须用单引号括起来；值中的单引号用两个连续的单引号表示。以感叹号（`!`）开头的属性被视为*秘密*属性。`factotum` 绝不会让秘密值离开其地址空间，并且在提示用户输入秘密值时会关闭键盘回显。

请求认证的程序通过提供*查询*来选择密钥。查询是一个元素列表，密钥必须匹配列表中的每一项。列表中的每个元素要么是一个 <code><i>attribute</i>=<i>value</i></code> 对（仅由包含完全相同属性/值对的密钥满足），要么是一个后跟问号的属性 <code><i>attribute</i>?</code>（由任意指定了该属性的密钥满足）。如果列表中的每一项都得到满足，则该密钥匹配该查询。例如，要选择前例中的 APOP 密钥，APOP 客户端进程可能会指定如下查询：

```
server=x.y.com proto=apop
```

在内部，`factotum` 的 APOP 模块会追加必须拥有 `user` 和 `!password` 属性的要求，在搜索合适密钥时形成如下查询：

```
server=x.y.com proto=apop user? !password?
```

`factotum` 的各个模块期望密钥具有某些约定俗成的属性。例如，`proto` 属性指定负责使用特定密钥的协议模块，而协议模块可能会期望其他约定属性（例如许多模块要求密钥具有 `!password` 属性）。额外的属性可以用作注释或作进一步区分，而无需 `factotum` 干预；例如，APOP 和 IMAP 邮件客户端按惯例会包含一个 `server` 属性，以便为认证选择适当的密钥。

与 SDSI 不同，Plan 9 中的密钥没有嵌套结构。这种设计使表示保持简单明了。如有必要，我们可以添加一个嵌套属性，或者像关系数据库那样添加一个指向另一条元组的属性，但到目前为止，这种简单的设计已经足够了。

为所有密钥采用简单的统一结构固然便于用户管理，但属性集合及其解释仍然因协议而异，有时可能颇为微妙。用户仍可能需要查阅手册以了解全部细节。许多属性（如 `proto`、`user`、`password`、`server`）是不言自明的，我们短期内的实践经验也没有发现在处理密钥方面存在什么特别困难。然而，当我们需要应对公钥及其繁多的组成部分时，事情很可能会变得复杂起来。

### 2.5. 保护密钥

必须防止秘密信息泄露到 `factotum` 之外。它们可能通过多种途径泄露：另一个进程可能调试该代理进程，代理进程可能被换出到磁盘，或者该进程可能主动披露密钥。最后一种最容易避免：密钥中的秘密信息会被明确标记，每当 `factotum` 打印密钥或查询新密钥时，都会小心避免显示秘密信息。（唯一的例外是“明文密码”协议，其内容就是发送 `user` 和 `!password` 属性的值。只有标记了 `proto=pass` 的密钥才允许通过该机制披露密码。）

防止前两种泄露需要内核的协助。在 Plan 9 中，每个进程都由 `/proc` 文件系统中的一个目录表示。借助该目录中的文件，其他进程（在具有适当访问权限的情况下）可以检查 `factotum` 的内存和寄存器。`/proc` 目录的默认访问位保护了 `factotum` 免受其他用户进程的访问。但是，我们还希望保护该代理免受同一用户所拥有的其他进程访问，既为了避免无心之失，也为了防止无人值守的终端被利用来窃取秘密密码。为此，我们向 `/proc` 添加了一条名为 `private` 的控制消息。一旦 `factotum` 进程将 `private` 写入其 <code>/proc/<i>pid</i>/ctl</code> 文件，就没有任何进程能够通过 `/proc` 访问 `factotum` 的内存。（Plan 9 没有诸如 `/dev/kmem` 之类的其他机制来访问进程内存。）

同样，代理的地址空间不应被换出到磁盘，以防未加密的密钥在交换介质上被发现。`/proc` 中的 `noswap` 控制消息可以阻止这种情况。`private` 和 `noswap` 都不是 `factotum` 专有的。像 `dossrv` 这样解析 FAT 文件系统的用户级文件服务器也可以使用 `noswap`，防止其缓冲区缓存被换出到磁盘。

尽管我们采取了这些预防措施，攻击者仍可能设法获取在某台机器上以主机所有者身份运行的进程的访问权限。虽然他们无法直接访问密钥，但仍可能利用本地的 `factotum` 替他们执行认证。对于某些密钥（例如锁定银行账户的密钥），我们希望有办法禁用此类访问，或至少能检测到它。这正是密钥中 `confirm` 属性的作用。每当访问带有 `confirm` 属性的密钥时，本地用户必须通过本地 GUI 确认该密钥的使用。下一节将描述具体机制。

我们尚未解决因有人重启或复位运行 `factotum` 的机器而可能造成的泄露。例如，有人可以将机器复位并用调试器而非内核重新引导，从而检查内存内容并找到密钥。我们还没有找到令自己满意的解决办法。

### 2.6. Factotum 事务

外部程序通过 `factotum` 的文件接口管理其内部密钥状态，即向 `/mnt/factotum/ctl` 文件写入文本形式的 `key` 和 `delkey` 命令。这两条命令都接收一个属性列表作为参数。`key` 使用给定属性创建一把密钥，并替换任何具有完全相同公共属性集合的现有密钥。`delkey` 删除所有匹配给定属性集合的密钥。读取 `ctl` 文件会返回一个密钥列表，每行一把，且只显示公共属性。下面的示例展示了这些交互过程。

```
% cd /mnt/factotum
% ls -l
-lrw------- gre gre 0 Jan 30 22:17 confirm
--rw------- gre gre 0 Jan 30 22:17 ctl
-lr-------- gre gre 0 Jan 30 22:17 log
-lrw------- gre gre 0 Jan 30 22:17 needkey
--r--r--r-- gre gre 0 Jan 30 22:17 proto
--rw-rw-rw- gre gre 0 Jan 30 22:17 rpc
% cat >ctl
key dom=bell-labs.com proto=p9sk1 user=gre
    !password='don''t tell'
key proto=apop server=x.y.com user=gre
    !password='bite me'
^D
% cat ctl
key dom=bell-labs.com proto=p9sk1 user=gre
key proto=apop server=x.y.com user=gre
% echo 'delkey proto=apop' >ctl
% cat ctl
key dom=bell-labs.com proto=p9sk1 user=gre
% 
```

（设置了 `l` 位的文件同一时间只能由一个进程打开。）

接口的核心是 `rpc` 文件。程序通过向 `rpc` 文件写入请求并读回回复来与 `factotum` 进行认证交互；这一序列称为一次 RPC *事务*（transaction）。请求和回复具有相同的格式：一个文本动词，后面可能跟着文本或二进制形式的参数。最常见的回复动词是 `ok`，表示成功。一次 RPC 会话以 `start` 事务开始，其参数是前文所述的密钥查询。启动后，RPC 对话通常由一系列 `read` 和 `write` 事务组成。如果对话成功，调用 `authinfo` 事务将返回本次事务中获知的身份信息。`attr` 事务则返回当前对话的属性列表，其中既包括 `start` 查询中给出的所有属性，也包括正在使用的密钥的所有公共属性。

作为 `rpc` 文件实际运作的示例，考虑一个邮件客户端连接到邮件服务器，并使用 POP3 协议的 APOP 质询/响应命令进行认证。这里涉及四个程序：邮件客户端 $`P_{C}`$、客户端 `factotum` $`F_{C}`$、邮件服务器 $`P_{S}`$ 和服务器 `factotum` $`F_{S}`$。所有认证计算都由 `factotum` 进程完成，邮件程序的作用仅仅是转发消息。

启动时，位于 `x.y.com` 的邮件服务器向其 `factotum` 发起一段 APOP 对话，以获取包含质询的欢迎横幅：

```math
\begin{array}{ll}
P_{S}\to F_{S}{:} & \texttt{start proto=apop role=server} \\
F_{S}\to P_{S}{:} & \texttt{ok} \\
P_{S}\to F_{S}{:} & \texttt{read} \\
F_{S}\to P_{S}{:} & \texttt{ok +OK POP3 }\textit{challenge}
\end{array}
```

<p></p>

获得质询后，服务器向客户端发送问候：

```math
\begin{array}{ll}
P_{S}\to P_{C}{:} & \texttt{+OK POP3 }\textit{challenge}
\end{array}
```

<p></p>

随后客户端通过与其 `factotum` 的 APOP 对话来获取响应：

```math
\begin{array}{ll}
P_{C}\to F_{C}{:} & \texttt{start proto=apop role=client} \\
 & \texttt{server=x.y.com} \\
F_{C}\to P_{C}{:} & \texttt{ok} \\
P_{C}\to F_{C}{:} & \texttt{write +OK POP3 }\textit{challenge} \\
F_{C}\to P_{C}{:} & \texttt{ok} \\
P_{C}\to F_{C}{:} & \texttt{read} \\
F_{C}\to P_{C}{:} & \texttt{ok APOP gre }\textit{response}
\end{array}
```

<p></p>

`factotum` 要求 `start` 请求包含 `proto` 属性，而 APOP 模块还要求额外包含 `role` 属性，但其他属性是可选的，仅用于缩小密钥搜索范围。在响应 `start` 事务之前，客户端 `factotum` 会查找一把用于后续对话的密钥。由于 `start` 请求中给出的参数，这把密钥必须具有公共属性 `proto=apop` 和 `server=x.y.com`；如前所述，APOP 模块还要求密钥具有 `user` 和 `!password` 属性。现在客户端已经从其 `factotum` 获得了响应，便将该响应发送给服务器：

```math
\begin{array}{ll}
P_{C}\to P_{S}{:} & \texttt{APOP gre }\textit{response}
\end{array}
```

<p></p>

同样地，服务器将这条消息传给它的 `factotum`，并获取另一条消息发回客户端：

```math
\begin{array}{ll}
P_{S}\to F_{S}{:} & \texttt{write APOP gre }\textit{response} \\
F_{S}\to P_{S}{:} & \texttt{ok} \\
P_{S}\to F_{S}{:} & \texttt{read} \\
F_{S}\to P_{S}{:} & \texttt{ok +OK welcome} \\[1ex]
P_{S}\to P_{C}{:} & \texttt{+OK welcome}
\end{array}
```

<p></p>

至此认证协议完成，服务器可以检索该协议所建立的信息：

```math
\begin{array}{ll}
P_{S}\to F_{S}{:} & \texttt{authinfo} \\
F_{S}\to P_{S}{:} & \texttt{ok client=gre} \\
 & \texttt{capability=}\textit{capability}
\end{array}
```

<p></p>

`authinfo` 数据是一组 <code><i>attr</i>=<i>value</i></code> 对，这里是客户端用户名和一个能力令牌。（建立共享秘密或提供双向认证的协议会通过添加相应的 <code><i>attr</i>=<i>value</i></code> 对来表明这一点。）服务器可以使用这个能力令牌将自身身份切换为客户端身份，正如前文所述。一旦切换了身份，服务器就可以访问并为客户端提供其邮箱服务。

还有另外两个文件为图形化的 `factotum` 控制界面提供了挂钩。第一个是 `confirm`，它允许用户对某些密钥的使用进行精细控制。如果一把密钥带有 `confirm=` 属性，那么用户必须批准该密钥的每一次使用。一个带有图形界面的独立程序会读取 `confirm` 文件以查看何时需要确认。该读取操作会阻塞，直到某次密钥使用需要批准为止，此时它会返回一行如下格式的数据：

<pre>
confirm tag=1 <i>attributes</i>
</pre>

请求批准使用具有这些公共属性的密钥。图形界面随后提示用户进行批准，并写回：

```
tag=1 answer=yes
```

（或 `answer=no`）。

第二个文件是 `needkey`，它用于转接密钥请求。在前面的 APOP 示例中，如果在 `start` 事务期间没有找到合适的密钥，`factotum` 会通过返回一条指明需要何种密钥的响应来表明失败：

```math
\begin{array}{ll}
F_{C}\to P_{C}{:} & \texttt{needkey proto=apop} \\
 & \texttt{server=x.y.com user? !password?}
\end{array}
```

<p></p>

典型的客户端随后会提示用户输入所需的密钥信息，通过 `ctl` 文件创建一把新密钥，然后重新发出 `start` 请求。如果 `needkey` 文件正处于打开状态，那么该事务不会失败，而是会阻塞，随后从 `/mnt/factotum/needkey` 文件的下一次读取会返回一行如下格式的数据：

<pre>
needkey tag=1 <i>attributes</i>
</pre>

图形界面随后提示用户输入所需的密钥信息，通过 `ctl` 文件创建密钥，然后写回 `tag=1` 以恢复该事务。

其余文件用于提供信息和调试。`proto` 文件包含受支持协议的列表（要查看系统支持哪些协议，只需 `cat` `/mnt/factotum/proto`），`log` 文件则包含操作日志以及通过 `debug` 控制消息启用的调试输出。

接下来的几节将说明系统服务如何使用 `factotum`。

## 3. 9P 中的认证

Plan 9 使用远程文件访问协议 9P \[Pike93\] 来连接文件服务器和远程进程等资源。9P 的最初设计在对话开始时包含若干特殊消息，用于对用户进行认证。多个用户可以共享同一条连接（例如当一台 CPU 服务器为连接到同一文件服务器的许多用户运行进程时），但每个用户都必须单独认证。该认证协议与 Kerberos \[Stei88\] 类似，它使用在客户端、文件服务器和认证服务器之间传递的一系列消息来验证用户、调用方机器和服务方机器的身份。这一设计的一个主要缺点在于认证方法由 9P 本身定义，无法更改。此外，由于没有机制将认证委托给外部（可信）代理，实现 9P 的进程除了支持文件服务之外，还必须包含大量密码学代码，仅仅为了实现协议开头的几条启动消息。

近期对 9P 的重新设计解决了若干超出本文范围的文件服务问题。在认证方面，有两个目标：第一，将认证细节从协议本身中移除；第二，允许外部程序执行协议中的认证部分。尤其是，我们希望有一种方法能够快速吸收诸如 SFS \[Mazi99\] 等其他系统中的优秀思想。

由于 9P 是一个文件服务协议，解决方案是引入一种新的文件类型来对外提供服务：*认证文件*（authentication file）。与 9P 服务的连接最初处于不允许任何常规文件访问的状态，但允许客户端通过新的 `fauth` 系统调用发送一条特殊消息来打开认证文件：

```
afd = fauth(int fd, char *servicename);
```

这里 `fd` 是用户已建立的到 9P 服务器的网络连接的文件描述符，`servicename` 是该服务器上所请求服务的名称（通常是要访问的文件子系统）。返回的文件描述符 `afd` 是一个唯一句柄，代表为当前连接向该服务进行认证而创建的认证文件；它类似于一个能力令牌。`afd` 所代表的认证文件在服务器上无法通过其他方式（例如通过文件名层次结构）寻址。在其他所有方面，它的行为都像普通文件；最重要的是，它接受标准的读和写操作。

为了证明自身身份，用户进程（通过 `factotum`）使用普通的读写操作在 `afd` 文件描述符上执行本文下一节所描述的认证协议。当客户端与服务器成功协商后，认证文件会改变状态，从而可以在 `mount` 中作为授权凭证使用。

一旦确立了身份，进程就将（现已验证的）`afd` 作为身份证明提交给 `mount` 系统调用：

```
mount(int fd, int afd, char *mountpoint,
      int flag, char *servicename)
```

如果 `mount` 成功，用户现在就对该挂载点下可见的文件层次结构拥有了适当的权限。

这一系列步骤具有多项优势。首先，实际的认证协议是通过常规读写而非特殊 9P 消息实现的，因此任何 9P 代理都无需特殊处理即可对其进行处理、转发、代理等操作。其次，通过读写认证文件来协商认证的工作可以委托给外部代理（尤其是 `factotum`）；实现 9P 会话客户端与服务器端的程序不再需要任何认证或密码学代码。第三，由于认证协议不由 9P 本身定义，因此易于更改，甚至可以动态协商。最后，由于 `afd` 的行为就像一个能力令牌，它也可以当作能力令牌来处理：传递给其他进程以授予其特定权限；保留起来以备日后再次需要认证时使用；或者将其关闭以确保没有其他进程能够使用它。

所有这些优势都源于将认证协商转移到对一个独立文件的读写操作上。正如 Plan 9 中常见的情况一样，让一种资源（这里是认证）可以通过类文件接口来访问，从*根本上*就减少了专门接口的需求。

### 3.1. Plan 9 共享密钥协议

除了 `factotum` 支持的各种标准协议之外，我们还使用一种共享密钥协议来实现原生 Plan 9 认证。该协议提供与旧版本系统的向后兼容性。引入新架构的原因之一，正是为了让我们能够在不久的将来用密码学安全性更高的协议来替换此类协议。

*P9sk1* 是一种共享密钥协议，它使用与最初 Kerberos 非常相似的票据。不同之处在于，我们将 Kerberos 票据中的过期时间替换为了一个随机数（nonce）参数和一个计数器。我们将其摘要如下：

```math
\begin{array}{ll}
C\to S{:} & \mathit{nonce}_{C} \\
S\to C{:} & \mathit{nonce}_{S},\mathit{uid}_{S},\mathit{domain}_{S} \\[1ex]
C\to A{:} & \mathit{nonce}_{S},\mathit{uid}_{S},\mathit{domain}_{S},\mathit{uid}_{C}, \\
 & \mathit{factotum}_{C} \\
A\to C{:} & K_{C}\{\mathit{nonce}_{S},\mathit{uid}_{C},\mathit{uid}_{S,}\,K_{n}\}, \\
 & K_{S}\{\mathit{nonce}_{S},\mathit{uid}_{C},\mathit{uid}_{S,}\,K_{n}\} \\[1ex]
C\to S{:} & K_{S}\{\mathit{nonce}_{S},\mathit{uid}_{C},\mathit{uid}_{S},K_{n}\}, \\
 & K_{n}\{\mathit{nonce}_{S},\mathit{counter}\} \\
S\to C{:} & K_{n}\{\mathit{nonce}_{C},\mathit{counter}\}
\end{array}
```

<p></p>

（这里 $`K\{x\}`$ 表示用 DES 密钥 $`K`$ 对 $`x`$ 进行加密。）前两条消息交换随机数和服务器标识。完成这次初始交换后，客户端联系认证服务器以获取一对加密票据，一张用客户端密钥加密，另一张用服务器密钥加密。客户端将服务器票据转发给服务器。服务器之所以相信这张票据是新鲜的，是因为其中包含 $`\mathit{nonce}_{S}`$；之所以相信这张票据来自认证服务器，是因为它是用服务器密钥 $`K_{S}`$ 加密的。这张票据本质上是认证服务器做出的一项声明，表明现在 $`\mathit{uid}_{C}`$ 与 $`\mathit{uid}_{S}`$ 共享秘密密钥 $`K_{n}`$。认证子（authenticator）$`K_{n}\{\mathit{nonce}_{S},\mathit{counter}\}`$ 使服务器确信客户端知道 $`K_{n}`$，因此必定是 $`\mathit{uid}_{C}`$。同理，认证子 $`K_{n}\{\mathit{nonce}_{C},\mathit{counter}\}`$ 使客户端确信服务器知道 $`K_{n}`$，因此必定是 $`\mathit{uid}_{S}`$。只需在每次生成新的认证子之前递增计数器，就可以在不重新联系认证服务器的情况下复用票据。

未来我们希望引入 p9sk1 的公钥版本，这样即使认证服务器不可用，也能完成认证。

### 3.2. 认证服务器

每个 Plan 9 安全域都有一台认证服务器（AS），所有用户都信任它保存完整的共享密钥集合。它还为用户提供和管理员提供管理密钥、创建和禁用账户等服务。它通常运行在一台独立机器上，几乎不运行其他服务。AS 包含两个服务：`keyfs` 和 `authsrv`。

`keyfs` 是一个用户级文件系统，负责管理一个加密的用户账户数据库。每个账户由一个目录表示，目录中包含以下文件：`key`，保存用于 p9sk1 的 Plan 9 密钥；`secret`，用于质询/响应协议（APOP、VNC、CHAP、MSCHAP、CRAM）；`log`，记录认证结果；`expire`，保存过期时间；以及 `status`。如果超过过期时间、连续认证失败次数超过 50 次，或者向 `status` 文件写入了 `disabled`，任何访问 `key` 或 `secret` 文件的尝试都会失败。

`authsrv` 是一个网络服务，负责为 p9sk1、APOP、VNC、CHAP、MSCHAP 和 CRAM 等协议代理共享密钥认证。远程用户也可以调用 `authsrv` 来修改自己的密码。

上一节已经介绍了 p9sk1 协议。各质询/响应协议在细节上有所不同，但都遵循如下总体结构：

```math
\begin{array}{ll}
C\to S{:} & \mathit{nonce}_{C} \\
S\to C{:} & \mathit{nonce}_{S},\mathit{uid}_{S},\mathit{domain}_{S} \\
C\to A{:} & \mathit{nonce}_{S},\mathit{uid}_{S},\mathit{domain}_{S}, \\
 & \mathit{hostid}_{C},\mathit{uid}_{C} \\
A\to C{:} & K_{C}\{\mathit{nonce}_{S},\mathit{uid}_{C},\mathit{uid}_{S,}\,K_{n}\}, \\
 & K_{S}\{\mathit{nonce}_{S},\mathit{uid}_{C},\mathit{uid}_{S,}\,K_{n}\} \\
C\to S{:} & K_{S}\{\mathit{nonce}_{S},\mathit{uid}_{C},\mathit{uid}_{S,}\,K_{n}\}, \\
 & K_{n}\{\mathit{nonce}_{S}\} \\
S\to C{:} & K_{n}\{\mathit{nonce}_{C}\}
\end{array}
```

<p></p>

密码修改协议为：

```math
\begin{array}{ll}
C\to A{:} & \mathit{uid}_{C} \\
A\to C{:} & K_{c}\{K_{n}\} \\
C\to A{:} & K_{n}\{\mathit{password}_{\mathit{old}},\mathit{password}_{\mathit{new}}\} \\
A\to C{:} & \mathit{OK}
\end{array}
```

<p></p>

为防止重放攻击，上述每种协议（以及 p9sk1）在加密前的明文中都包含一个标签，用于指明该密文在协议中的角色。在上面的概览中我们省略了这些标签。

### 3.3. 协议协商

我们没有为特定服务强行规定特定协议，而是实现了一个协商元协议 *p9any*，用来选择实际使用的认证协议。如今 Plan 9 上的所有原生服务都使用 p9any。

这个元协议很简单。被叫方发送一个以空字符结尾、形如下式的字符串：

```math
\begin{array}{l}
\texttt{v.}n\texttt{ }\mathit{proto}_{1}\texttt{@}\mathit{domain}_{1}\texttt{ }\mathit{proto}_{2}\texttt{@}\mathit{domain}_{2}\texttt{ ...}
\end{array}
```

<p></p>

其中 *n* 是十进制版本号，$`\mathit{proto}_{k}`$ 是该 `factotum` 持有其密钥的协议名称，$`\mathit{domain}_{k}`$ 是该密钥有效的域名。主叫方随后回复

<pre>
<i>proto</i>@<i>domain</i>
</pre>

以表明其选择。最后被叫方回复

```
OK
```

任何其他字符串都表示失败。此时，选定的协议正式开始。最后的定长回复是为了在选定协议要求主叫方而非被叫方发送第一条消息时，能够方便地划分 I/O 流边界。

借助这个协商元协议，只需更改通信双方 `factotum` 代理所掌握的密钥，就可以在不修改任何应用程序的情况下更换 Plan 9 服务底层使用的认证协议。

p9any 在某种程度上容易受到中间人攻击：攻击者可以通过篡改数据流来限制可选协议的范围。不过我们认为这是可以接受的，因为攻击者无法强迫任何一方选用它不愿意使用的算法。

## 4. Factotum 的库接口

虽然程序可以通过文件系统接口访问 `factotum` 的服务，但更常见的做法是使用封装了这些交互的 C 库。该库包含多个例程，并非全部都与本文相关，但以下几个示例应该能体现其风格。

首先，考虑使用 9P 挂载远程文件服务器的问题。前文已经说明了 `fauth` 和 `mount` 系统调用如何将认证文件 `afd` 用作能力令牌，但尚未说明 `factotum` 如何管理 `afd`。该库提供了一个例程 `amount`（带认证的挂载），大多数程序会优先使用它，而不是直接调用底层的 `fauth` 和 `mount`。`amount` 会调用 `factotum` 来验证 `afd`；以下是完整代码：

```
int
amount(int fd, char *mntpt,
	int flags, char *aname)
{
	int afd, ret;
	AuthInfo *ai;

	afd = fauth(fd, aname);
	if(afd >= 0){
		ai = auth_proxy(afd, amount_getkey,
			"proto=p9any role=client");
		if(ai != NULL)
			auth_freeAI(ai);
	}
	ret = mount(fd, afd, mntpt,
		flags, aname);
	if(afd >= 0)
		close(afd);
	return ret;
}
```

其中参数 `fd` 是由 `open` 或 `dial` 为新建立的文件服务器连接所返回的文件描述符。与 `factotum` 的对话发生在对 `auth_proxy` 的调用中，该调用以密钥查询的形式指定了要使用的认证协议（这里是元协议 `p9any`）以及所扮演的角色（`client`）。`auth_proxy` 会读写 `factotum` 的文件以及认证文件描述符 `afd`，以验证用户访问该服务的权限。如果调用成功，存放在 `AuthInfo` 结构体中的任何辅助数据都会被释放。无论如何，随后都会带着（可能已经过验证的）`afd` 调用 `mount`。9P 服务器可以通过让 `fauth` 系统调用失败来表明访问该服务不需要认证。

`auth_proxy` 的第二个参数是一个函数（这里是 `amount_getkey`），当认证过程需要密码或质询响应等秘密信息时会被调用。当然，该函数会通过向 `/mnt/factotum/ctl` 文件写入 `key` 消息来将这些数据提供给 `factotum`。

尽管在本例中传给 `auth_proxy` 的最后一个参数只是一个简单字符串，但一般而言它可以是类似 `printf` 的格式化打印说明符，从而方便构造更复杂的密钥查询。

再来看另一个示例：Plan 9 的 `cpu` 服务。它把本地设备导出给远程机器上的 shell 进程，通常用于将本地屏幕和键盘连接到一台性能更强的计算机。就本质而言，`cpu` 是名为 `exportfs` \[Pike93\] 的服务的超集；后者允许一台机器看到另一台机器文件命名空间的任意部分，例如将网络设备导出给另一台机器用于网关转发。不过，`cpu` 不只是 `exportfs`，因为它还负责传递中断等信号，并协商远程 shell 的初始环境。

认证一个 `cpu` 实例需要两端的 `factotum` 进程配合：本地客户端以终端上的用户身份运行，远程服务器端以服务器机器的主机所有者身份运行。以下是两端的示意代码：

```
/* client */
int
p9auth(int fd)
{
	AuthInfo *ai;

	ai = auth_proxy(fd, auth_getkey,
		"proto=p9any role=client");
	if(ai == NULL)
		return -1;

	/* start cpu protocol here */
}

/* server */
int
srvp9auth(int fd, char *user)
{
	AuthInfo *ai;

	ai = auth_proxy(fd, NULL,
		"proto=p9any role=server");
	if(ai == NULL)
		return -1;
	/* set user id for server process */
	if(auth_chuid(ai, NULL) < 0)
		return -1;

	/* start cpu protocol here */
}
```

`auth_chuid` 封装了利用（服务器）内核的 `caphash` 和 `capuse` 文件更改用户 ID 的协商过程。请注意，虽然客户端进程可以通过 `auth_getkey` 向用户询问新密钥，但服务器机器（通常是以伪用户作为主机所有者的共享机器）会将获取密钥的函数设为 `NULL`。

## 5. 安全存储

`factotum` 将密钥存放在易失性内存中，这些密钥必须在引导时以某种方式初始化。因此，必须为 `factotum` 配备一个持久存储，比如一张软盘，上面存放着一个密钥文件，其中包含引导期间要复制到 `/mnt/factotum/ctl` 中的命令。但可移动介质携带不便且容易失窃。密钥也可以加密后存放在共享文件系统中，但前提是访问该文件系统本身并不需要先用到这些密钥。即便密钥用用户密码加密，窃贼也很可能通过字典攻击得手。本地存储的其他风险还包括机械故障或电池耗尽导致内容丢失。因此，为了方便和安全起见，我们在网络中提供了一个 `secstore`（安全存储）服务器，用来保存每位用户的永久密钥列表，即*密钥文件*。

`secstore` 是一个用于存放加密数据的文件服务器，仅在引导期间使用。它必须提供强认证，并能抵御被动和主动协议攻击，同时对客户端的假定不超过一个密码。一旦 `factotum` 加载了密钥文件，后续的文件加密或认证存储就可以通过标准机制完成。

支撑 `secstore` 的密码学技术是一种称为 PAK \[Boyk00\] 的加密密钥交换协议，类似于 EKE \[Bell93\]、SRP \[Wu98\] 或 SPEKE \[Jabl\]。我们选择 PAK，是因为它附带了与 Diffie-Hellman 强度等价的证明；早期某些加密密钥交换协议及实现中的微妙缺陷促使我们格外谨慎。概述而言，PAK 协议如下：

```math
\begin{array}{ll}
C\to S{:} & C,g^{x}H \\
S\to C{:} & S,g^{y},\mathit{hash}(g^{\mathit{xy}},C,S) \\
C\to S{:} & \mathit{hash}(g^{\mathit{xy}},S,C)
\end{array}
```

<p></p>

其中 $`H`$ 是客户端 $`C`$ 与服务器 $`S`$ 之间预先共享的秘密。PAK 有多种变体，这些变体散见于主要关注密码学性质证明的论文中。为了方便实现者，我们将我们实际使用的具体版本的描述提炼出来，放进了本文的附录。Plan 9 开源许可证允许在此背景下使用朗讯的加密密钥交换专利。

作为防范密码失窃的额外防线，我们（在加密信道 $`C\to S`$ 内）会提供经由 RADIUS 服务器验证的信息，例如硬件令牌生成的数字 \[RFC2138\]。这提供了双因素认证，使得任何社会工程学攻击都可能需要同时欺骗两名独立的管理员。

存储在服务器上的密钥文件使用 AES（Rijndael）在 CBC 模式下加密，带有 10 字节初始化向量和尾部认证填充。这一切对 `secstore` 用户都是不可见的。就此而言，它对 `secstore` 服务器本身也是不可见的；如果将来 AES 工作模式完成标准化并设计了新的加密格式，客户端可以在不修改服务器的情况下直接实现。`secstore` 有意不进行备份；我们预期用户使用不止一个 `secstore`，或者将密钥文件保存到可移动介质上并妥善锁存。用户密码经哈希后生成 PAK 协议中使用的 $`H`$；密码的另一个不同哈希值则用作文件加密密钥。最后，在客户端与 `secstore` 之间已认证的加密信道内还提供了一条修改密码的命令，它通过发送新的 $`H`$ 来完成密码变更；为保证一致性，客户端进程必须同时拉取并重新加密所有文件。

`factotum` 启动时会拨号连接本地的 `secstore`，检查用户是否拥有账户。如果有，它会提示用户输入 `secstore` 密码并获取密钥文件。PAK 协议确保双向认证，并防止被动窃听者或主动中间人对密码发起字典攻击。保存在密钥文件中的密码可以是长随机字符串，非常适合较简单的质询/响应认证协议。这样，用户只需记住一个较弱的密码，就能对分散在多个认证域中、未作修改的遗留应用程序实现强健的“单点登录”认证。

## 6. 传输层安全

由于 Plan 9 操作系统旨在用于必须直面攻击、没有防火墙或 VPN 保护的网络组件中，我们力求确保所有应用程序都使用经过适当双向认证和加密的信道。实现这一目标的主要工具是 TLS 1.0 \[RFC2246\]。（TLS 1.0 与 SSL 3.0 几乎相同，我们的软件设计为可与这两种标准的实现互操作。）

TLS 定义了一个记录层协议，通过使用共享秘密进行消息摘要和加密来保证消息的完整性与机密性。我们将这一服务实现为一个内核设备，尽管也可以通过调用独立程序以略高的开销来完成。TLS 内核设备的库接口如下：

```
int pushtls(int fd, char *hashalg,
    char *cryptalg, int isclient,
    char *secret, char *dir);
```

给定一个文件描述符、消息摘要算法和加密算法的名称以及共享秘密，`pushtls` 会返回一个用于加密连接的新文件描述符。（最后一个参数 `dir` 用于接收 TLS 设备中与新连接关联的目录名。）该函数的命名类比于 Research Unix 以及 Plan 9 前两个版本的流 I/O 系统所支持的“push”操作。由于添加加密简单到只需把一个文件描述符替换为另一个，因此为特定网络服务添加加密通常轻而易举。

Plan 9 的共享密钥认证协议在完成认证的同时会附带建立一个 56 位的共享秘密。像 `cpu` 和 `exportfs` 这样的原生 Plan 9 网络服务使用这些协议进行认证，然后带着这个共享秘密调用 `pushtls`。

在记录层之上，TLS 还规定了一个使用公钥建立会话秘密的握手协议。该协议广泛用于 HTTP 和 IMAP4 以提供服务器认证，但如果使用客户端证书，也可以提供双向认证。库函数

```
int tlsClient(int fd, TLSconn *conn)
```

负责处理初始握手并返回 `pushtls` 的结果。返回时，它会向 `conn` 结构体填入所使用的会话 ID 以及服务器出示的 X.509 证书，但并不尝试验证该证书。尽管 X.509 证书最初的设计意图是配合公钥基础设施使用，但其可靠部署一直长期滞后且问题重重，因此我们采取了更简单的策略：仅将 X.509 证书视为公钥的一种表示形式，转而依赖一个由本地管理的 SHA1 指纹（thumbprint）目录，让应用程序决定在何种用途下信任哪些公钥。

## 7. 相关工作与讨论

Kerberos 是最早的分布式认证系统之一，它将一组认证票据保存在名为票据缓存（ticket cache）的临时文件中。票据缓存由 Unix 文件权限保护。一个保存票据缓存文件名的环境变量，使得不同的并发登录会话可以使用不同的票据缓存。用户通过输入自己的 Kerberos 密码进行登录。登录程序使用 Kerberos 密码从认证服务器获取一张临时的票据授予票据（ticket-granting ticket），用它初始化票据缓存，随后便忘掉该密码。在本次登录会话期间，其他应用程序可以使用这张票据授予票据替自己代表用户签发票据。用户注销时，票据缓存即被删除 \[Stei88\]。票据缓存免去了用户每次需要认证时都输入密码的麻烦。

安全 shell SSH 进一步发展了这一思想，用一个连接到用户级程序（称为代理）的命名 Unix 域套接字取代了临时文件。一旦 SSH 代理启动并加载了一个或多个 RSA 私钥，SSH 客户端就可以利用它代为执行 RSA 认证。在没有代理的情况下，SSH 通常会使用从加密磁盘文件读取的 RSA 密钥或基于口令的认证，而这两种方式在每次需要认证时都必须提示用户输入口令 \[Ylon96\]。自认证文件系统 SFS 使用了类似的代理 \[Kami00\]，不仅用于管理客户端认证密钥的使用，还用于验证服务器公钥 \[Mazi99\]。

`factotum` 是这一演进过程的合乎逻辑的延续，它将特定于程序的 SSH 或 SFS 代理替换为能够服务于众多不同程序的通用代理。所有程序共用一个代理，就无需为每个程序各准备一个代理。它还允许程序本身与协议无关，因此，例如可以构建一个类似 SSH 的程序，让它能够使用 `factotum` 支持的任何协议，而该程序本身完全不必了解这些协议。传统上每个程序都需要自己实现每一种认证协议，这是一个 $`O(n^{2})`$ 的编码问题，而 `factotum` 将其降为了 $`O(n)`$。

先前关于代理的工作主要集中在客户端向服务器进行认证的场景。反过来看，Sun Microsystems 的可插拔认证模块（PAM）是为类 Unix 操作系统提供通用认证机制的最早尝试之一 \[Sama96\]。如果没有像 PAM 这样的中心机制，系统策略就会分散绑定在各个网络服务的实现中。例如，在典型的 Unix 系统上，如果系统管理员决定不再允许使用明文密码进行认证，就必须修改五六个不同服务器（`rlogind`、`telnetd`、`ftpd`、`sshd` 等）的配置文件。PAM 通过将特定认证机制的细节隐藏在一个通用库接口背后解决了这个问题。在系统级配置文件的指引下，应用程序通过动态加载相应的共享库来选择特定的认证机制。PAM 在 Sun 的 Solaris 以及部分 Linux 发行版上得到了广泛使用。

`factotum` 通过代理方法达成了相同的目标。`factotum` 是唯一需要创建能力令牌的进程，因此所有网络服务器都可以作为不受信任的用户运行（例如 Plan 9 的 `none` 或 Unix 的 `nobody`），这大大减轻了服务器存在缺陷并被攻破时所能造成的危害。事实上，如果在 Unix 上实现 `factotum` 并配以类似于 Plan 9 能力设备的机制，那么像 `su` 和 `login` 这样的老牌程序就再也不必以 “setuid root” 的方式安装了。

其他一些系统（例如 Password Safe \[Schn\]）将多个密码存放在一个加密文件中，让用户只需记住一个密码。我们的 `secstore` 解决方案与此不同，它将存储放置在网络中经过加固的位置上，因此加密文件更不易被窃取以进行离线字典攻击，而且在用户拥有多台计算机时同样方便可用。相比之下，微软的 Passport 系统 \[Micr\] 也将凭据存放在网络中，但集中存放在一个价值极高的单一目标上。Passport 有一项重要特性是与电子商户建立信任关系，这超出了我们的讨论范围。`secstore` 的架构与 Perlman 和 Kaufman 的方案 \[Perl99\] 几乎完全相同，但采用了更新的加密密钥交换技术。与他们一样，我们主要选择防御针对 `secstore` 的外部攻击；如果需要对服务器上的文件本身提供额外保护，可以采用分布式技术 \[Ford00\]。

我们有意识地选择将加密、消息完整性和密钥管理放在应用层（TLS，位于第 4 层之上），而不是像 IPsec 那样放在第 3 层。这使网络协议栈结构更简单，更易于与应用程序集成，而且最重要的是，网络管理更加容易——因为我们可以根据 TCP 端口号识别出是哪个应用程序出了问题。与 IPsec 相比，TLS 确实存在遭遇伪造 TCP Reset 攻击的可能，但我们认为随机化的 TCP 序列号已经足以应对这一问题。与其他 TLS 库不同，Plan 9 不要求应用程序把 `write` 调用改成 `sslwrite`，而只需在启动时添加几行代码即可 \[Resc01\]。

## 8. 结论

编写安全代码并非易事。栈攻击、逻辑错误以及编译器和操作系统中的缺陷，都可能让攻击者得以颠覆服务的预期执行流程。如果服务器进程拥有高权限用户（例如 Unix 上的 `root`）的权限，那么攻击者也就拥有了同样的权限。`factotum` 让我们能够将特权执行限制在单个进程内，其核心代码只有几千行。无论通过人工还是自动手段，验证这样一个进程都要比验证所有服务器容易得多，也更不容易出错。

这些想法的实现已包含在贝尔实验室的 Plan 9 第四版中，可从 `http://plan9.bell-labs.com/plan9` 免费获取。

## 致谢

William Josephson 参与实现了 `secstore` 中的密码修改功能。我们感谢 Phil MacKenzie 和 Martín Abadi 对设计早期部分提出的宝贵意见。Chuck Blake、Peter Bosch、Frans Kaashoek、Sape Mullender 以及 Lakshman Y. N.（其中大多是荷兰人）对本文提出了有益建议。Russ Cox 获得了 Fannie and John Hertz Foundation 奖学金的资助。

## 参考文献

\[Bell93\] S.M. Bellovin and M. Merritt, “Augmented Encrypted Key Exchange,” Proceedings of the 1st ACM Conference on Computer and Communications Security, 1993, pp. 244 - 250.

\[Boyk00\] Victor Boyko, Philip MacKenzie, and Sarvar Patel, “Provably Secure Password-Authenticated Key Exchange using Diffie-Hellman,” Eurocrypt 2000, 156-171.

\[RFC2246\] T . Dierks and C. Allen, “The TLS Protocol, Version 1.0,” RFC 2246.

\[Ford00\] Warwick Ford and Burton S. Kaliski, Jr., “Server-Assisted Generation of a Strong Secret from a Password,” IEEE Fifth International Workshop on Enterprise Security, National Institute of Standards and Technology (NIST), Gaithersburg MD, June 14 - 16, 2000.

\[Jabl\] David P. Jablon, “Strong Password-Only Authenticated Key Exchange,” `http://integritysciences.com/speke97.html`.

\[Kami00\] Michael Kaminsky. “Flexible Key Management with SFS Agents,” Master’s Thesis, MIT, May 2000.

\[Mack\] Philip MacKenzie, private communication.

\[Mazi99\] David Mazières, Michael Kaminsky, M. Frans Kaashoek and Emmett Witchel, “Separating key management from file system security,” Symposium on Operating Systems Principles, 1999, pp. 124-139.

\[Micr\] Microsoft Passport, `http://www.passport.com/`.

\[Perl99\] Radia Perlman and Charlie Kaufman, “Secure Password-Based Protocol for Downloading a Private Key,” Proc. 1999 Network and Distributed System Security Symposium, Internet Society, January 1999.

\[Pike95\] Rob Pike, Dave Presotto, Sean Dorward, Bob Flandrena, Ken Thompson, Howard Trickey, and Phil Winterbottom, “Plan 9 from Bell Labs,” Computing Systems, **8**, 3, Summer 1995, pp. 221-254.

\[Pike93\] Rob Pike, Dave Presotto, Ken Thompson, Howard Trickey, Phil Winterbottom, “The Use of Name Spaces in Plan 9,” Operating Systems Review, **27**, 2, April 1993, pp. 72-76 (reprinted from Proceedings of the 5th ACM SIGOPS European Workshop, Mont Saint-Michel, 1992, Paper nº 34).

\[Resc01\] Eric Rescorla, “SSL and TLS: Designing and Building Secure Systems,” Addison-Wesley, 2001. ISBN 0-201-61598-3, p. 387.

\[RFC2138\] C. Rigney, A. Rubens, W. Simpson, S. Willens, “Remote Authentication Dial In User Service (RADIUS),” RFC2138, April 1997.

\[RiLa\] Ronald L. Rivest and Butler Lampson, “SDSI—A Simple Distributed Security Infrastructure,” `http://theory.lcs.mit.edu/~rivest/sdsi10.ps`.

\[Schn\] Bruce Schneier, Password Safe, `http://www.counterpane.com/passsafe.html`.

\[Sama96\] Vipin Samar, “Unified Login with Pluggable Authentication Modules (PAM),” Proceedings of the Third ACM Conference on Computer Communications and Security, March 1996, New Delhi, India.

\[Stei88\] Jennifer G. Steiner, Clifford Neumann, and Jeffrey I. Schiller, “*Kerberos*: An Authentication Service for Open Network Systems,” Proceedings of USENIX Winter Conference, Dallas, Texas, February 1988, pp. 191-202.

\[Wu98\] T. Wu, “The Secure Remote Password Protocol,” Proceedings of the 1998 Internet Society Network and Distributed System Security Symposium, San Diego, CA, March 1998, pp. 97-111.

\[Ylon96\] Ylonen, T., “SSH—Secure Login Connections Over the Internet,” 6th USENIX Security Symposium, pp. 37-42. San Jose, CA, July 1996.

## 附录：PAK 协议摘要

设 $`q>2^{160}`$ 和 $`p>2^{1024}`$ 为素数，满足 $`p=\mathit{rq}+1`$ 且 $`r`$ 不是 $`q`$ 的倍数。取 $`h\in Z_{p}^{*}`$ 使得 $`g\equiv h^{r}`$ 不等于 1。这些参数可由用于 DSA 的 NIST 算法选定，是公开的固定值。客户端 $`C`$ 知道一个秘密 $`\pi`$，并计算 $`H\equiv(H_{1}(C,\ \pi))^{r}`$ 和 $`H^{-1}`$，其中 $`H_{1}`$ 是一个输出 $`Z_{p}^{*}`$ 中随机元素的哈希函数，$`H^{-1}`$ 可通过最大公约数算法求得。（所有算术均在模 $`p`$ 下进行。）客户端事先通过私有信道将 $`H^{-1}`$ 交给服务器 $`S`$。要发起一条新连接时，客户端生成一个随机值 $`x`$，计算 $`m\equiv g^{x}H`$，然后呼叫服务器并发送 $`C`$ 和 $`m`$。服务器检查 $`m\ne 0\ \mathrm{mod}\ p`$，生成随机值 $`y`$，计算 $`\mu\equiv g^{y}`$、$`\sigma\equiv(mH^{-1})^{y}`$，然后发送 $`S`$、$`\mu`$ 和 $`k\equiv\mathit{sha1}(\text{“server”},C,S,m,\mu,\sigma,H^{-1})`$。接着客户端计算 $`\sigma=\mu^{x}`$，验证 $`k`$，并发送 $`k'\equiv\mathit{sha1}(\text{“client”},C,S,m,\mu,\sigma,H^{-1})`$。随后服务器验证 $`k'`$，双方开始使用会话密钥 $`K\equiv\mathit{sha1}(\text{“session”},C,S,m,\mu,\sigma,H^{-1})`$。在已发表的 PAK 版本中，服务器名称 $`S`$ 被包含在初始哈希 $`H`$ 内，但这样做在我们的应用中不太方便，因为服务器可能有多个等价的名称。

MacKenzie 已经证明 \[Mack\]，等价性证明 \[Boyk00\] 可以经过改编以覆盖我们的版本。

## 注释

本文曾以略有不同的形式发表于 *Proc. of the 2002 Usenix Security Symposium,* San Francisco。
