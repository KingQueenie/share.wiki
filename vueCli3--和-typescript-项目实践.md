## 1. typescript入门
### 1.1 基本数据类型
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
### 1.2 内置对象
* ECMAScript
```
let b: Boolean = new Boolean(1)
let e: Error = new Error('Error occurred')
let d: Date = new Date()
let r: RegExp = /[a-z]/
```
* DOM 和 BOM，有Document、HTMLElement、Event、NodeList 等
```
let body: HTMLElement = document.body
```
### 1.3 任意值
* any 类型的变量，允许被赋值为任意类型
```
let anything: any = 'seven'
anything = 7
```
* 变量如果在声明的时候，未指定其类型，没有赋值，会被推断成 any 类型，不做类型检查
```
let anything;
anything = 'seven'
anything = 7
```
### 1.4 类型推论
若没有指定类型，ts会推断出一个类型
```
let anything = 'seven' // 推断为string类型
anything = 7 // 会报错
```
### 1.5 联合类型
使用 | 分隔每个类型。

当不确定联合类型的变量哪个类型的时：
* 只能访问该变量类型里共有的属性或方法：
```
function getLength(something: string | number): number {
    return something.length
    // something.toString() // 报错
}
```
* 可以使用**类型断言**来手动指定一个值的类型，通过 <类型>值 或 值 as 类型
```
function getLength(something: string | number): number {
    if ((<string>something).length) { // 或 something as string
        return (<string>something).length;
    } else {
        return something.toString().length;
    }
}
```
* 联合类型的变量在被赋值时，会根据类型推论推断出一个类型
### 1.7 type
* **类型别名**，用来给一个类型起个新名字
```
type Name = string
let name: Name = 'king'
```
* **字符串字面量类型**，用来约束取值只能是某几个字符串中的一个
```
type EventNames = 'click' | 'scroll' | 'mousemove'
function handleEvent(ele: Element, event: EventNames) { // event只能取这三种字符串，否则报错
    // do something
}
```
### 1.8 接口（对象类型）
使用接口（Interfaces）来定义对象的类型，接口一般首字母大写
```
// 定义的属性必须严格匹配，不允许增加或减少
interface Person {
    name: string;
    age: number;
}
// 可选属性
interface Person {
    name: string;
    age?: number;
}
// 定义任意属性，
interface Person {
    name: string;
    age?: number;
    readonly id: number;
    [propName: string]: any;
}
```
> 一旦定义了任意属性，那么确定属性和可选属性的类型都必须是它的类型的子集。例如，若定义[propName: string]: string，则确定属性和可选属性都必须是string类型
 
* 类型+方括号
```
let fibonacci: number[] = [1, 2, 3]
```
* Array<elemType>
```
let fibonacci: Array<number> = [1, 2, 3]
```
* 用接口表示数组
```
interface NumberArray {
    [index: number]: number
}
let fibonacci: NumberArray = [1, 2, 3]
```
### 1.10 元组
数组合并了相同类型的对象，而元组合并了不同类型的对象
```
let tom: [string, number] = ['Tom', 25]

// 可以只赋值其中一项
let tom: [string, number]
tom[0] = 'Tom'

// 当添加越界的元素时，其类型会被限制为元组中每个类型的联合类型：
let tom: [string, number]
tom = ['Tom', 25]
tom.push('male')
tom.push(true) // 报错
```
### 1.11 函数类型
* 函数声明
```
function sum(x: number, y?: number): number {
    return x + y
}
```
* 函数表达式
```
const mySum: (x: number, y: number) => number = (x: number, y: number): number => {
    return x + y
}
```
> 第一个 => 用来表示函数的定义，左边是输入类型，需要用括号括起来，右边是输出类型；第二个=>是箭头函数
* 用接口或type定义函数的形状
```
// 1. 接口
interface SumFunc {
   (x: number, y: number): number
}
// 2. type，tslint更建议使用这种方式
type SumFunc = (x: number, y: number) => number
const mySum: SumFunc = (x: number, y: number) => {
   return x+y
}
```
### 1.12 类
TypeScript 有三种访问修饰符：
* public 修饰的属性或方法是公有的，可以在任何地方被访问到，默认是 public；
* private 修饰的属性或方法是私有的，外部和子类都不能访问；当构造函数修饰为 private 时，该类不允许被继承或者实例化；
* protected 修饰的属性或方法是受保护的，在子类中允许被访问；当构造函数修饰为 protected 时，该类只允许被继承，不允许被实例化
```
class Animal {
  public name
  protected constructor (name) {
    this.name = name
  }
}
class Cat extends Animal {
  constructor (name) {
    super(name)
  }
}
let a = new Animal('Jack') // 报错
let c = new Cat('Jack')
```
















