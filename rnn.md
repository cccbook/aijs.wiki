# RNN -- 循環神經網路

1. RNN 的訓練要用 BPTT (Back Propagation Through Time)
2. 學習的時候要做 Clipping ，限制梯度範圍，這樣才不會一下飛出去！(導致 NaN : Not a Number 發生)

影片

* [周莫烦:什么是循环神经网络 RNN (深度学习)? What is Recurrent Neural Networks (deep learning)?](https://www.youtube.com/watch?v=EEtf4kNsk7Q&t=18s)
  * [什么是 LSTM RNN 循环神经网络 (深度学习)? What is LSTM in RNN (deep learning)?](https://morvanzhou.github.io/tutorials/machine-learning/ML-intro/2-4-LSTM/)
* [李宏毅 - ML Lecture 21-1: Recurrent Neural Network (Part I)](https://youtu.be/xCGidAeyS4M?t=24m17s)
  * [ML Lecture 21-2: Recurrent Neural Network (Part II)](https://www.youtube.com/watch?v=rTqmWlnwz_0&list=PLJV_el3uVTsPy9oCRY30oBPNLCo89yu49&index=31)

文章：

1. [The Unreasonable Effectiveness of Recurrent Neural Networks](http://karpathy.github.io/2015/05/21/rnn-effectiveness/)
2. [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)

## Attention -- hierarchical neural attention encoder

* [The fall of RNN / LSTM](https://medium.com/@culurciello/the-fall-of-rnn-lstm-2d1594c74ce0)

