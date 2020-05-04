# SMS

## When send

Ring Up.
If the error has occurred, retry.

## SMS Format

```
    // 顧客名 @todo IDにする
    var text = 'N' + customer.name + ',';
    // 日付
    text += 'T' + date(customer) + ',';
    // 今回徴収額
    text += 'M' + collection.toString() + ',';
    // 負債
    text += 'D' + customer.debt.toString() + ',';
    for (var i = 0; i < _otcList.length; i++) {
      if (_otcList[i].preuse > 0 || _otcList[i].preadd > 0) {
        // 薬ID
        text += 'K' + _otcList[i].code + ',';
        // 今回チェックした個数
        text += 'C' + _otcList[i].preuse.toString() + ',';
        // 今回追加した個数
        text += 'A' + _otcList[i].preadd.toString() + ',';
      }
    }
    return text;
```

Example:
NJAMULA TOBIASI,T05/04 16:08,M3000,D0,K4549980139074,C1,A1,
