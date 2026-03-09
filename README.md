graph TD
    subgraph Step0 [啟用前條件]
    A[設備初始化: PK81501 Stop / K30031 Stop] --> B[閥門狀態設定: YV/TV/PV Close/Man]
    end

    Step0 --> Step1[抽真空階段]

    subgraph Step1
    C[PV30120 100% & K30031 Run] --> D{壓力是否 < 120 torr?}
    D -- 否 --> D
    D -- 是 --> E[PV30120/YV30089/YV30092 Close & K30031 Stop]
    end

    Step1 --> Step2[持壓測試]

    subgraph Step2
    F[持壓計時 30 min] --> G{結果確認?}
    G -- 成功 --> H[進入下階段 3-2]
    G -- 失敗 --> I[取消程序 3-1 & 故障排除]
    end
