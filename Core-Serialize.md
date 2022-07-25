シリアライズ
==========

Lumino では boost::serialization や cereal に似た方法で、オブジェクトのシリアライズを行うことができます。

基本的なサンプル
----------

```cpp
struct Unit {
    ln::String name; // 名前
    int hp;          // 体力
    int atk;         // 攻撃力

    void serialize(ln::Archive& ar) {
        ar & LN_NVP(name);
        ar & LN_NVP(hp);
        ar & LN_NVP(atk);
    }
};
```

### JSON 文字列へシリアライズする

```cpp
Unit unit { U"UnitA", 100, 42 };
ln::String json = ln::JsonSerializer::serialize(unit).unwrap();
```

結果は次のようになります。

```json
{
    "name": "UnitA",
    "hp": 100,
    "atk": 42,
}
```

### JSON 文字列からデシリアライズする

```cpp
Unit unit;
ln::JsonSerializer::deserialize(json, &unit);
```

Object の派生クラスのシリアライズ
----------

```cpp
class Unit : public ln::Object {
private:
    ln::String name; // 名前
    int hp;          // 体力
    int atk;         // 攻撃力

public:
    void serialize(ln::Archive& ar) override {
        ar & LN_NVP(name);
        ar & LN_NVP(hp);
        ar & LN_NVP(atk);
    }
};
```

### JSON 文字列へシリアライズする

```cpp
Ref<Unit> unit = makeObject<Unit>();
unit.name = U"UnitA";
unit.hp = 100;
unit.atk = 42;
ln::String json = ln::JsonSerializer::serialize(unit).unwrap();
```

### JSON 文字列からデシリアライズする

```cpp
Ref<Unit> unit = ln::JsonSerializer::deserialize<Unit>(json).unwrap();
```

