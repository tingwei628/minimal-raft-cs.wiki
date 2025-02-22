- 分布式共識 ( distributed consensus ) 解決的是「如何讓多個節點同意同一個結果」的問題。
- 複製 ( replication ) 解決的是「如何讓數據在多個節點上保持可用」的問題。
差別 :
- 複製可以不涉及共識：例如，有些系統採用最終一致性（eventual consistency），數據副本之間可能暫時不一致，更新會隨時間傳播。
- 共識可以不涉及複製：例如，在分布式鎖或事務提交中，節點需要就某個決策達成一致，但不一定需要複製數據。


Ref: \
https://raft.github.io \
https://eli.thegreenplace.net/2020/implementing-raft-part-0-introduction/ \
https://www.freecodecamp.org/news/in-search-of-an-understandable-consensus-algorithm-a-summary-4bc294c97e0d/ \