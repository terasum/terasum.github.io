{
  "title": "比特币交易签名覆盖哪些数据",
  "date": "2017-12-18",
  "url": "/posts/bitcoin-sighash/",
  "description": "Alice 签完名，Bob 还能追加自己的输入吗？从一笔共同付款看节点怎样重建签名摘要，以及 SIGHASH_ALL 和 ANYONECANPAY 各自约束哪些字段。",
  "categories": [
    "区块链"
  ],
  "tags": [
    "Bitcoin",
    "交易验证"
  ],
  "cover": "banners/bitcoin-sighash.webp"
}

*What a Bitcoin transaction signature commits to*

Alice 和 Bob 凑钱付一张账单。商家收 60,000 聪，Alice 手里有一笔 50,000 聪的未花费输出，Bob 准备用自己的输入补齐余款和手续费。两个人的签名设备不在一起。能不能让 Alice 先签好，把交易发给 Bob，等他加上自己的输入再广播？

如果 Alice 的钱包按普通付款的方式签名，Bob 加完输入，她就得再签一次。哪怕商家的地址和金额一个字节都没动，节点也会拒绝她原来的签名。要弄清缘由，可以看一眼脚本执行到 `OP_CHECKSIG` 时，节点手里究竟有什么。

## 节点拿什么验签

以 SegWit v0 的公钥哈希支付（P2WPKH）为例，Alice 提供公钥和一份签名。签名末尾还跟着一个字节，告诉节点该按哪条规则计算摘要。这个字节常见的值是 `0x01`，也就是 `SIGHASH_ALL`。

节点知道自己正在检查哪个输入，也能查到它引用的旧输出。它把交易版本、锁定时间、当前输入引用的旧输出、旧输出金额等数据按规定顺序写成字节，再做两次 SHA-256。公钥和签名要验证的就是这个结果。对于一笔有多个输入的交易，节点会分别算出每个输入要验证的摘要。

![节点用交易和 Alice 的旧输出重建摘要，再用见证中的公钥和签名执行 ECDSA 验签。](/diagrams/sighash-verification.svg)

图中有两处需要从不同地方取数。Alice 那笔 50,000 聪写在上一笔交易的输出里，这次付款的输入通过前序交易 ID 和输出序号引用它。假如离线钱包收到的金额是 49,000 聪，哪怕地址、私钥和付款交易全对，它也会签出另一份摘要。节点用旧输出里的 50,000 聪验签，这个差异就暴露了。

如果在签名设备和节点里分别打印送进哈希函数的字节，可以直接找到金额。紧挨着金额之前的是 `scriptCode`。对 Alice 的 P2WPKH 输入，旧输出里的锁定脚本只有 `00 14 <20 字节公钥哈希>`。计算摘要时，钱包取出这 20 字节，写成 `19 76 a9 14 <公钥哈希> 88 ac`。开头的 `19` 表示后面的脚本长 25 字节。再往后读八个字节，就是 50,000 聪的小端编码 `50 c3 00 00 00 00 00 00`。

![验签时三项数据从哪里来。旧输出，提供金额和锁定条件。当前输入，指定引用的交易和序号。见证，提供公钥与签名。](/diagrams/bitcoin-sighash-detail-1.svg)


另一个值得对照的位置是末尾。在见证数据里，节点从 DER 签名后面取出一个字节的类型标志。构造摘要时，同一个值按四字节小端整数写入。Alice 选择普通付款时，这四个字节是 `01 00 00 00`。若钱包只写一个字节，即使前面的金额和脚本都正确，双方算出的摘要也会不同。

## Bob 加入输入，改动了哪些字节

在 `SIGHASH_ALL` 下，摘要里有一项叫 `hashPrevouts`。钱包依次取出每个输入引用的旧输出，把这些引用拼起来再做两次哈希。Alice 签名时这里只有她的一项。等 Bob 加入，节点看到的列表多了一项，算出来的值自然不同。全部输入的序列号也通过 `hashSequence` 一起参与计算。

![只追加 Bob 的输入时，ALL 要求 Alice 重签，ALL 加 ANYONECANPAY 则保留原签名。](/diagrams/sighash-add-input.svg)

如果 Alice 同意让 Bob 稍后加钱，她可以在签名前选用 `ALL | ANYONECANPAY`，标志值为 `0x81`。下面这段 Python 可以直接运行。为方便看清字节，用重复的 `11` 和 `22` 分别表示两笔前序交易的哈希，序列号取相同的值。我们只比较受追加输入影响的两项。

```python
from hashlib import sha256
from struct import pack

def hash256(data):
    return sha256(sha256(data).digest()).digest()

alice = bytes.fromhex("11" * 32) + pack("<I", 0)
bob = bytes.fromhex("22" * 32) + pack("<I", 1)

def input_hashes(outpoints, flag):
    if flag == 0x81:
        return bytes(32), bytes(32)
    assert flag == 0x01
    sequences = pack("<I", 0xfffffffd) * len(outpoints)
    return hash256(b"".join(outpoints)), hash256(sequences)

before = input_hashes([alice], 0x01)
after = input_hashes([alice, bob], 0x01)
assert before[0] != after[0] and before[1] != after[1]
assert input_hashes([alice], 0x81) == input_hashes([alice, bob], 0x81)
```

第一条断言里，引用旧输出的字节从 36 个变成了 72 个，序列号从 4 个字节变成了 8 个。即使两人的序列号相同，把它写两遍也会改变哈希。第二条断言里，两项各占固定的 32 个零字节。当前输入的引用、金额和序列号另有各自的位置，Alice 的授权依然绑定她那笔钱。

再看收款的一端。两种模式都用同样的方法计算 `hashOutputs`。每个输出依次写入八字节金额、脚本长度和收款脚本，再把所有输出顺序拼接，做两次 SHA-256。Bob 能追加输入，但如果他再加一个找零输出，哪怕商家原封不动地收到 60,000 聪，Alice 的签名也需要重做。

这也给最初那张账单带来一个实际问题。如果 Alice 只签了一笔给商家 60,000 聪的输出，Bob 后来补进来的输入值 20,000 聪，那么总输入就是 70,000 聪，剩余的 10,000 聪全部成了手续费。两人若打算只付 1,000 聪手续费，给 Bob 的 9,000 聪找零就得在 Alice 签名以前写好。能晚点决定的是 Bob 用哪一笔钱，找零却要提前商量。

## 如果每个人只想固定自己的那笔输出

有时参与者事先只能确定自己那一份收款条件。这时可以考虑 `SIGHASH_SINGLE`。它按位置配对。签输入 0 时，摘要覆盖输出 0 的金额和脚本。签输入 1 时，覆盖的是输出 1。假设 Alice 在输入 0，商家在输出 0，改动输出 1 的找零金额不会破坏 Alice 的这份签名，把商家的金额从 60,000 改成 59,999 却会。实现里若把输出按金额重新排序，商家的位置也可能随之改变。

![SINGLE 按输入位置选择输出。Alice 签输入 0，配对输出 0。修改输出 0，商家金额变化，需要重签。只改输出 1，不改变她所承诺的那笔输出。](/diagrams/bitcoin-sighash-detail-2.svg)


单用 `SINGLE`，其他输入引用的旧输出仍在摘要里。希望各方分别准备好自己的输入和对应输出，再由一人组装交易，可以用 `SINGLE | ANYONECANPAY`。在 SegWit v0 下，一对输入和输出可以一起从位置 0 移到位置 1，只要验签时按新位置取到的仍是原来那笔输出。相比之下，`SIGHASH_NONE` 连对应输出也留给别人决定。用它给这张账单签名，Alice 就无法凭自己的签名保证商家收到钱。

回到钱包界面，Alice 真正需要核对的是商家收到多少、找零给谁，以及签完以后 Bob 还需要改哪一项。如果两人的输入都已选好，普通的 `ALL` 就够了。如果只差 Bob 选用哪份旧输出，先定好商家和找零，再用 `ALL | ANYONECANPAY`，Alice 才能签一次就离开。
