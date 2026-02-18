# 人材紹介オペレーションフロー図

## 1. CA (候補者担当) フロー

候補者（求職者）に対する、集客から入社後フォローまでのオペレーション流れです。

```mermaid
flowchart TD
    subgraph CA_Flow [CA: 候補者担当オペレーション]
        direction TB

        Start((開始))

        %% 1. 集客
        subgraph Phase1 [1. 母集団形成・アプローチ]
            Op1[スカウト媒体DB検索] --> Op2[スカウトメール送信]
            Op2 --> Op3[面談予約獲得]
        end

        %% 2. 面談
        subgraph Phase2 [2. 面談・求人紹介]
            Op3 --> Op4[キャリア面談実施<br>転職軸/スキル棚卸し]
            Op4 --> Op5[求人紹介・打診]
            Op5 --> Op6[応募意思の獲得]
        end

        %% 3. 選考対策
        subgraph Phase3 [3. 書類・面接対策]
            Op6 --> Op7[レジュメ添削<br>職務経歴書/履歴書]
            Op7 --> Op8[社内推薦依頼 to RA]
            Op8 --> Op9[面接対策実施<br>想定問答/模擬面接]
        end

        %% 4. 意思決定支援
        subgraph Phase4 [4. 意向上げ・クロージング]
            Op9 --> Op10[面接後感想ヒアリング]
            Op10 --> Op11[志望度確認・グリップ]
            Op11 --> Op12[内定・条件提示の解説]
            Op12 --> Op13[退職交渉アドバイス]
            Op13 --> Op14[入社承諾]
        end

        %% 5. フォロー
        subgraph Phase5 [5. 入社後フォロー]
            Op14 --> Op15[入社前連絡]
            Op15 --> Op16[入社後定着支援]
            Op16 --> End((完了))
        end

        Phase1 --> Phase2
        Phase2 --> Phase3
        Phase3 --> Phase4
        Phase4 --> Phase5
    end
```

## 2. RA (企業担当) フロー

クライアント企業に対する、新規開拓から売上計上までのオペレーション流れです。

```mermaid
flowchart TD
    subgraph RA_Flow [RA: 企業担当オペレーション]
        direction TB

        Start((開始))

        %% 1. 開拓
        subgraph Phase1 [1. 新規開拓・案件獲得]
            Op1[ターゲット選定・リスト作成] --> Op2[テレアポ・メール・DM]
            Op2 --> Op3[商談・ヒアリング<br>経営課題/採用要件/競合情報]
            Op3 --> Op4[契約締結<br>基本契約書/覚書]
        end

        %% 2. 求人化
        subgraph Phase2 [2. 求人設計・共有]
            Op5[求人票 JD 作成<br>※差別化要素の言語化] --> Op6[社内システム登録]
            Op6 --> Op7[CAへの求人共有会<br>※マッチング要件のすり合わせ]
        end

        %% 3. 選考管理
        subgraph Phase3 [3. 推薦・選考ハンドリング]
            Op8[CAからの推薦受付] --> Op9[推薦状・書類チェック]
            Op9 --> Op10[企業へ推薦]
            Op10 --> Op11[書類選考結果回収]
            Op11 --> Op12[面接日程調整<br>※CAと連携]
            Op12 --> Op13[面接後フィードバック回収<br>※企業側の温度感確認]
        end

        %% 4. 成約
        subgraph Phase4 [4. 条件交渉・クロージング]
            Op13 --> Op14[内定獲得・オファーレター受領]
            Op14 --> Op15[条件交渉・入社日調整]
            Op15 --> Op16[入社承諾書の回収]
        end

        %% 5. 請求
        subgraph Phase5 [5. 売上計上・フォロー]
            Op16 --> Op17[入社確認]
            Op17 --> Op18[請求書発行]
            Op18 --> End((完了))
        end

        Phase1 --> Phase2
        Phase2 --> Phase3
        Phase3 --> Phase4
        Phase4 --> Phase5
    end
```

## 3. CA・RA 連携フロー

両者がどのように連携し、候補者と企業の橋渡しを行うかの時系列フローです。

```mermaid
sequenceDiagram
    participant Client as 求人企業
    participant RA as RA (対企業)
    participant CA as CA (対候補者)
    participant Candidate as 候補者

    Note over Client, RA: 【求人獲得フェーズ】
    RA->>Client: 新規開拓・アポイント
    RA->>Client: ヒアリング・契約締結
    Client->>RA: 求人票（JD）要件定義
    RA->>RA: 求人票作成・システム登録
    RA->>CA: 求人共有（要件・魅力の伝達）

    Note over CA, Candidate: 【母集団形成・面談フェーズ】
    CA->>Candidate: スカウト送信・集客
    Candidate->>CA: 面談予約
    CA->>Candidate: キャリア面談（希望ヒアリング）
    CA->>Candidate: 求人紹介（RA案件の提示）

    Note over RA, CA: 【推薦・選考フェーズ】
    Candidate->>CA: 応募承諾
    CA->>RA: 推薦状作成・社内推薦
    RA->>Client: 候補者推薦（書類提出）
    Client->>RA: 書類選考結果
    RA->>CA: 結果共有・面接日程調整依頼
    CA->>Candidate: 面接対策・日程調整

    Note over Client, Candidate: 【面接・内定フェーズ】
    Client->>Candidate: 面接実施（複数回）
    RA->>Client: 面接フィードバック回収・意向確認
    CA->>Candidate: 感想回収・意向上げ
    Client->>RA: 内定・条件提示
    RA->>CA: 条件通知・条件交渉
    CA->>Candidate: 条件面談・クロージング（入社承諾）

    Note over Client, Candidate: 【入社・請求フェーズ】
    Candidate->>Client: 入社
    RA->>Client: 成功報酬請求
    CA->>Candidate: 入社後フォロー
```
