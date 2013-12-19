# 古いバージョンからの移行

## 0.5.0/0.6.0から0.7.0へ
0.7.0より前のバージョンではマスタ側データベースのテーブルに`created_at` `updated_at`というカラムがありましたが、0.6.0の時点で使わなくなっていたため、0.7.0では削除しました。これらの項目はNOT NULL制約が付いているため、0.7.0からinsertすると制約違反になります。

対応としては、マスタ側のデータベースで`created_at` `updated_at` を drop column するか、データをexportしたあと 

    otama_drop_database -c config.yaml
    otama_create_database -c config.yaml

でテーブルを作り直してimportしてください。
