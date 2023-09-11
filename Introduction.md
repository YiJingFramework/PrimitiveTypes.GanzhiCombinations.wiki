# 简介

此包提供了一些类型，以表示干支的组合。目前包括 `Ganzhi` 和 `TianganOrDizhi` 两个类型。

## 干支

此包中的 `Ganzhi` 可以表示六十甲子中的一对干支。在 [YiJingFramework.Nongli](https://github.com/YiJingFramework/Nongli/wiki) 中，就使用了此类型以表示年月日时。

此类型要求干支的阴阳是相互匹配的，不存在“甲丑”之类的情况，并且内部只使用一个数字来记录它在六十甲子中的情况，而非分别记录天干和地支。这边给一个相对简单的用例：

```csharp
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GanzhiCombinations;

var jiazi = Ganzhi.FromGanzhi(Tiangan.Jia, Dizhi.Zi);
var yichou = jiazi.Next(1);
Console.WriteLine($"{jiazi} 的下一个是 {yichou:C}"); // Jiazi 的下一个是 乙丑

var bingyin = Ganzhi.FromIndex(yichou.Index + 1);
Console.WriteLine(bingyin.Index); // 3

var (bing, _) = bingyin;
var yin = bingyin.Dizhi;
Console.WriteLine($"{bingyin:C} -> {bing:C} {yin:C}"); // 丙寅 == 丙 寅
```

## 天干或地支

此包中的 `TianganOrDizhi` 表示一个天干或一个地支。在某些不需要或者无法区分天干地支的情况下可能比较方便：

```csharp
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GanzhiCombinations;

Random random = new Random(0);

IEnumerable<TianganOrDizhi> EnumerateEntities()
{
    for(; ; )
    {
        var isTiangan = random.Next(0, 2) is 0;
        if (isTiangan)
            yield return Tiangan.FromIndex(random.Next(1, 10 + 1));
        else
            yield return Dizhi.FromIndex(random.Next(1, 12 + 1));
    }
}

var entites = EnumerateEntities().Take(10).ToArray();
Console.WriteLine(string.Concat(entites)); // YouWuJiSiMaoWuSiZiHaiMao
Console.WriteLine();

Console.WriteLine("1");
Console.WriteLine(entites[1].IsTiangan); // False
Console.WriteLine(entites[1].TryAsTiangan(out var tiangan1, out var dizhi1)); // False
Console.WriteLine(dizhi1); // Wu
Console.WriteLine();

Console.WriteLine("2");
Console.WriteLine(entites[2].IsDizhi); // False
Console.WriteLine(entites[2].TryAsTiangan(out var tiangan2)); // True
Console.WriteLine(tiangan2); // Ji
Console.WriteLine(entites[2].TryAsDizhi(out var dizhi2)); // False
Console.WriteLine();

Console.WriteLine("0");
Console.WriteLine((Dizhi)entites[0]); // You
try
{
    Console.WriteLine((Tiangan)entites[0]);
}
catch(Exception e)
{
    Console.WriteLine(e.GetType()); // System.InvalidCastException
}
Console.WriteLine();
```
