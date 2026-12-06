# 五问审计 · startup-clones-oss（2026-12-05）

- 基线 commit：`7b584c8`（发布版：去掉商业包的挂载点，测试计数按干净检出重算）；远端 `https://github.com/aidless/startup-clones.git`，**本轮零 push**。
- 规模：`find . -name '*.py' | xargs wc -l` → **18,210 行**；测试 `pytest --co -q` 逐目录求和 → **595**；干净检出实测 **554 passed / 41 skipped / 0 failed in 43.39s**（同一命令第二次 41.33s）。
- 语料：`filing-lens/data/` 为空（0 文件），需要 164MB 语料的 41 条靠 11 处 `pytest.skip` 守卫自动跳过。

---

## 一、性能 ×100

**未单独测量（本仓库没有 164MB 语料，13MB 级的 10-K 一份都没有）**；但 `filing-lens/filinglens/edgar.py` 与 `startup-clones` 逐字相同（`git -C startup-clones show HEAD:filing-lens/filinglens/edgar.py | diff -q - filing-lens/filinglens/edgar.py` → 无输出），所以 `startup-clones/notes/five-questions-2026-12-05.md §一` 的实测直接适用：

- 13MB 10-K：`parse` 26.49–30.65s，`extract_tables` 占 83%（21.93s）、`html_to_text` 4.51s、查询本身 7.4ms/条；
- 跳过表格抽取后 **30.65s → 5.86s（5.23×）**，答案逐字相同。

**本仓库面对的差异**：没有语料就测不出绝对秒数，只能测小夹具（`fixtures.FAKE_10K_HTML` 是 KB 级，计时全在 10ms 量级，不构成判据）→ 记为"未测量"，不编造倍数。

## 二、删一半代码保留功能

**裁决：做不到，本轮删除 0 行。** 18,210 行的一半 = 9,105 行。

- 七个内核各自独立（独立 `pyproject.toml`、互不 import），删任一个都是少一个产品形态。
- 本仓库相对 `startup-clones` 已经"删"过一轮：`go-to-market/` 整包不发布（`pytest.ini:4` 注释「维护者的商业包，不在这个仓库里」），这是**唯一一次真实的删除**，靠它把测试从 604 降到 541（+根目录 54 = 595）。
- 剩余可删的只有"配置残留"级的：`pytest.ini` 的 `pythonpath` 仍列一个不存在的 `go-to-market` 目录（`pytest.ini:11`），删它是 1 行、0 功能影响——但这不叫"删一半"。

**测试全绿口径**：`554 passed / 41 skipped`，改动前后一致（本轮只改 README 数字）。

## 三、找出所有边界与漏洞

| 类别 | 查了什么 | 结论 | 证据 |
|---|---|---|---|
| 文档承诺 vs 实测 | 根 README 三处"599" | **错**：实测 595（554 过 / 41 跳） | `README.md:5,9,108`（已修）；`pytest --co -q` 求和 595 |
| 自洽性 | README:108 的分项加起来 | **自身也矛盾**：54+156+85+89+75+66+16+47=588，+8(go-to-market)=596 ≠ 599；实测根目录测试是 **54** 不是 47 | 同上，已按实测重写 |
| 子项目文档 | `filing-lens/README.md:196` | **正确**：554 passed / 41 skipped（7b584c8 重算过） | 与实测一致 |
| 死配置 | `pytest.ini` 的 `pythonpath` 含不存在的 go-to-market | 无害（pytest 7.4.4 忽略不存在的 sys.path 段，`pytest --co -q` EXIT=0） | 实测 |
| 守卫依赖 | 41 条 skip 靠 11 处 `pytest.skip` | **脆弱**：少一处守卫就整片变红——`startup-clones-oss-dryrun`（本仓库的前一版）只剩 1 处守卫，干净检出 **24 failed / 9 errors** | `grep -rn 'pytest.skip\|pytestmark.*skipif'`：oss 11 / dryrun 1 |
| 稳定性 | 首轮后台跑 `timeout 180` 被杀（卡在约 12%） | **偶发挂起一次，未复现**：两次复跑 43.39s / 41.33s。未定位（不编造原因） | WALL=180.04s 的 job 输出 |
| 并发/网络 | 全离线、无服务、无 GPU | 本轮未涉（未测量） | — |

**本轮唯一真修**：根 README 头号数字（599 → 595，并注明"干净检出 554 passed + 41 skipped"）。

## 四、假设无限时间，重审方案

**当前最贵的一个决定：三个仓库靠手工复制维持同源。**

证据链：
1. `edgar.py` 三份逐字相同（oss / dryrun / startup-clones HEAD）；
2. 但守卫与 README 数字已经漂移——dryrun 只剩 1 处 skip 守卫，干净检出红 33 条；oss 的根 README 数字比实际多 4 条；
3. `startup-clones/scripts/make_public_repo.sh` 存在（且有未提交修改），说明"生成公开版"本来是想自动化的。

- **真该改 vs 只是更优雅**：真该改，但方式不是"再改一遍 README"，而是让公开仓库成为**生成物**：`make_public_repo.sh` 生成目录 + CI 里校验（README 数字由 `pytest --co -q` 求和写入）。
- 迁移成本：低–中（脚本已在，补一个校验步骤 ~30 行；把 oss 变成"产物仓库"需要一次 git 历史决策）。
- 回滚点：生成脚本不改变源仓库；产物仓库随时可回退到当前 HEAD。
- **只是更优雅**：把三个仓库合并成 monorepo 用 sparse-checkout 分发——收益相同、风险更大，不做。

## 五、顶级工程师会打磨的差距

1. **已做**：README 三处数字按实测重写（595 / 554+41 / 根目录 54）。
2. **待做（判据明确）**：把 `with_tables=False` 从 `startup-clones` backport 到本仓库（1 个参数 + 1 处调用）→ 判据：`filing-lens` 全套件仍 157/156 条全绿，且 `ask` 在语料到位时解析时间下降（与源仓库同比 5.23×）。**本轮未做**：三仓库手工同步已漂移，先定真源（§四）再同步。
3. **待做**：README 数字生成器 → 判据：CI 里断言"README 里的数字 == `pytest --co -q` 求和"，不一致则红（门要能失败）。
4. **待做**：`pytest.ini` `pythonpath` 去掉 `go-to-market`（1 行）。

---

## 待办 / 未做

- [ ] backport `with_tables` 性能改动（§五-2）——先定真源。
- [ ] 根 README 数字改成生成物 + CI 门（§五-3）。
- [ ] 41 条 skip 的 11 处守卫没有反向验证（"守卫失效必须红"的反证测试）；dryrun 的实证说明缺守卫会红，但没有自动化判据。
- [ ] 偶发挂起（§三）未定位：两次复跑均 43s，需要至少 3 次重复才能判"偶发"，本轮只跑到 2 次。

## 收尾必答

- **五条裁决**：①性能=未单独测量，同源代码在源仓库实测 5.23×，本仓库未 backport；②删一半=做不到（0 行，唯一真删已由 go-to-market 移除完成）；③边界=修 README 3 处，记 1 次未复现挂起；④重审=主结论是"公开仓库应当是生成物"；⑤打磨=4 条待做各带判据。
- **一句话最值得先做**：把公开仓库变成 `make_public_repo.sh` 的产物并在 CI 里校验 README 数字——现在三份手抄的东西已经有 33 条测试的差距了。
