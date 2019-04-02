# 主題：神經網路

## 數學基礎 (重要 !)

* [梯度下降法](https://misavo.com/view/ai/gradientDescendent.md)
* [反傳遞算法](https://misavo.com/view/ai/backPerceptron.md)
    * [反傳遞算法的案例](https://misavo.com/view/ai/backPerceptronByHand.md)
    * [反傳遞算法 — 還有用自創的梯度符號講解反傳遞過程的照片](https://medium.com/%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/%E5%8F%8D%E5%82%B3%E9%81%9E%E7%AE%97%E6%B3%95-283ddc173eae)
* [Wikipedia: Activation function](https://en.wikipedia.org/wiki/Activation_function)
    * [激勵函數](https://zh.wikipedia.org/wiki/%E6%BF%80%E6%B4%BB%E5%87%BD%E6%95%B0)

## 理論基礎

* 自動微分 -- 

    * [附录D——自动微分（Autodiff）](https://www.cnblogs.com/royhoo/p/Autodiff.html)
* [陳鍾誠 -- 反傳遞算法](https://misavo.com/view/ai/backPerceptron.md)
    * nn6 自動微分 -- https://github.com/ccc-js/nn6/blob/master/lib/func.js
    * nn6 反傳遞 -- https://github.com/ccc-js/nn6/blob/master/lib/gate.js
* [十分鐘系列 -- 專為程式人寫的神經網路導論 (以反傳遞演算法為入門磚) (Slideshare)](https://www.slideshare.net/ccckmit/ss-93434977)
* [Andrej Karpathy blog -- Hacker's guide to Neural Networks](http://karpathy.github.io/neuralnets/)


後半 Becoming a Backprop Ninja 當中，da,db,dc,dx 代表梯度，而不是微分符號 (這很容易誤解）

```
da = a.grad
db = b.grad
....
dx = x.grad
```

為了避免誤解，我改用 gx 代表 f 對 x 的梯度，也就是：

```
ga = a.grad
gb = b.grad
....
gx = x.grad
```

於是我們得到

所以才會有下列推導

```
var x = a * b;
// and given gradient on x (gx), we saw that in backprop we would compute:
var ga = b * gx;
var gb = a * gx;
```

這個推導其實對應到下列程式

```js
var multiplyGate = function(){ };
multiplyGate.prototype = {
  forward: function(u0, u1) {
    // store pointers to input Units u0 and u1 and output unit utop
    this.u0 = u0;  // u0 = a
    this.u1 = u1;  // u1 = b
    this.utop = new Unit(u0.value * u1.value, 0.0);
    return this.utop;
  },
  backward: function() {
    // take the gradient in output unit and chain it with the
    // local gradients, which we derived for multiply gate before
    // then write those gradients to those Units.
    this.u0.grad += this.u1.value * this.utop.grad; // da = b * dx
    this.u1.grad += this.u0.value * this.utop.grad; // db = a * dx
  }
}
```

## 參考

* [周莫烦 YouTube : 秒懂神经网络（系列）](https://www.youtube.com/watch?v=lAaCeiqE6CE&list=PLXO45tsB95cJ0U2DKySDmhRqQI9IaGxck) -- 共約 20 集，每集約5分鐘
  * [科普: 神经网络的黑盒不黑 (深度理解神经网络)](https://www.youtube.com/watch?v=Yp29JqL_dd4)
* [人工智慧 -- 神經網路簡介](https://misavo.com/view/ai/neural.md)
  * [用十分鐘理解 《神經網路發展史》 (Slideshare)](https://www.slideshare.net/ccckmit/ss-69447809)
  * [人工智慧 -- 實作：單層感知器 (Perceptron)](https://misavo.com/view/ai/perceptron.md)
  * [人工智慧 -- 實作：多層感知器與反傳遞演算法](https://misavo.com/view/ai/backprop.md)
  * [Andrej Karpathy blog -- Hacker's guide to Neural Networks](http://karpathy.github.io/neuralnets/)
  * [十分鐘系列 -- 專為程式人寫的神經網路導論 (以反傳遞演算法為入門磚) (Slideshare)](https://www.slideshare.net/ccckmit/ss-92157430)