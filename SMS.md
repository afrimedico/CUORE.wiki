# SMS

## When send

Ring Up.
If the error has occurred, retry.

## SMS Format

```
    // 送信者
    var text = '@' + user['name'] + ',';
    // 顧客名
    text += 'N' + customer.name + ',';
    // 日付
    text += 'T' + date(customer) + ',';
    // 今回徴収額
    text += 'M' + collection.toString() + ',';
    // 負債
    text += 'D' + customer.debt.toString() + ',';
    for (var i = 0; i < _otcList.length; i++) {
        // 薬ID
        text += 'K' + _otcList[i].code + ',';
        // 今回チェックした個数
        text += 'C' + _otcList[i].preuse.toString() + ',';
        // 今回追加した個数
        text += 'A' + _otcList[i].preadd.toString() + ',';
    }
```

Example:
@xthw8SPKv8Rf5hcIRbK1qi193dt1,NJAMULA TOBIASI,T05/04 16:26,M1000,D0,K4549980139074,U1,A0,
Eチェック時写真ID
V追加時写真ID
