# 1. typescript入门
## 1.1 基本数据类型
基本数据类型包括：boolean、number、string、null、undefined 以及 ES6 中的新类型 Symbol。
```
// 布尔值
let isShow: boolean = false

// 数字
let num: number = 6

// 字符串
let name: string = "bob"

// null 和 undefined
let u: undefined = undefined
let n: null = null
// undefined 和 null 是所有类型的子类型，可以赋值给其他类型
let num: number = undefined

// void 可以用 void 表示没有任何返回值的函数
function alertName(): void {
    alert('My name is Tom');
}
```
