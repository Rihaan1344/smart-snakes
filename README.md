# Smart Snakes

This repository contains code I've made as I followed my courses.
It's called smart snakes because... I use python(a snake),
and I do ML stuff(so it's smart?) haha very funny.



## Structure and Contents

##### 1) [Feature Engineering](feature_engineering_course): 

The very first AI-related course I attempted. Looking back, it wasn't so wise
to begin with feature engineering 😅

I did the first few sessions, realised I could barely understand it,
and stopped. I may resume it later, but that's that for now.

##### 2) [Data Preprocessing](data_preprocessing_course):

MUCH better than the first course I did. I interacted and got a hold of
pandas and sklearn. The mathematics of preprocessing began making sense as well
(scaling, one hot encoding, feature selection, PCA, etc...)

Models, however, were only briefly covered here(which isn't bad, a good
idea of data preprocessing makes the rest of the journey far easier).

##### 3) [Supervised ML](supervised_ml_course):

Moved on from preprocessing to linear models, decision trees, 
bayesian models, SVMs, etc...

Complete pipelines were now easy to make. Hyperparameter tuning
was also explored.

Model interpretation was also something I briefly explored in this course.
It changed my way of thinking of AI from "how do you build a model with
a good R2 score" to "what does this data tell me, and what did my model learn", something which would come in VERY handy at AIYA, an internship I attended later
at Singapore, were EDA and interpreting your models were given great weightage.

Check out my work there in [this repository](https://github.com/Rihaan1344/AIYA-S26).

Neural networks and the actual math behind all these algorithms however,
was still a massive mystery.

##### 4) [Deep Learning](deep_learning_course):

This course mostly consisted of two things - coding up a Neural
Network from scratch(only numpy) and some libraries like tensorflow
and pytorch(just introductions) to help with this concept.

I'd begun this course, then realised the instructor barely explained the math.
So I looked online, learnt the math, and ended up making the whole thing
on my own, without the course.

I also ended up making a tensor-based autograd system, although quite primitive(it only supports
certain shapes during broadcasting) and I packaged that 
into a library named [ArachnePy](https://github.com/Rihaan1344/arachnepy).

Although there is a stable version, I'm still working on updating it :-)

Check it out!

##### 5) [Learning Pytorch](learning_pytorch):

Being satisfied with my knowledge of the math underneath,
and my new-found ability to explain these concepts to anyone almost
intuitively, I decided to work with pytorch's abstractions.

I'm currently following a course for it on Udemy. Right now,
I'm working with CNNs, following which I will delve into architectures like
resnets and YOLO. By the end of the course, I would be able to build my
own GPT, which is very exciting, although theres a long way to go!

##### 6) [Salary Prediction](salary_pred):

This was the very first dataset I worked on(I got terrible scores the first time),
and I ended up revisiting it often to see how much I'd improved!

It tracks all the version I worked on. However, I realised far too late
that the dataset is synthetic, soooo when I rushed to my parents to show it, 
and they asked "oh which currency is the salary in?" I... I had no answer.

The final version, along with a minimal interface made in streamlit, is
available [here](https://github.com/Rihaan1344/salary-predictor).


## Course Links

1) [Data Preprocessing](https://www.udemy.com/course/data-pre-processing-for-machine-learning-in-python/?couponCode=MT261214G1)
- Overall an excellent course, although you may have to 
look online to get further clarity on the mathematics mentioned.

2) [Supervised ML](https://www.udemy.com/course/supervised-machine-learning-in-python/?couponCode=CP260518SUMMXIN#instructor-1)
- Same review, same instructor, same caveat, although the problem
of a lack of mathematical explanation is much more prominent,
especially because of concepts like SVMs and SHAP(which I had trouble with).

3) [Learning Pytorch](https://www.udemy.com/course/neural-networks-in-python-a-guide-for-beginners/learn/lecture/20348257#overview)
- So far it's going GREAT, the math is explained in detail,
formulas are walked through thoroughly, and the intuition behind them
is also explained beautifully.

## What Next?

Currently, I'm just working on the Pytorch course. CNNs will be done soon,
after which I have different vision architectures.

I also NEED to work on ArachnePy, this pytorch course
helped me understand so much more of the math, and all
that is 100% getting implemented.

Another thing I'm working on, is my [Week Without Walls project](https://github.com/Rihaan1344/www).
Well, it began as WWW project, but I'm now pursuing it as a passion project
because it failed. It's essentially a game-like physical visualisation
of a neural network. The AI-related code is fairly simple, though I had restrictions
as the version of python I was running(micropython on an ESP32), doesn't support numpy.

I had to get it from a github repo, and even that is slightly incomplete.
So I had to make a neural network for that. Did I mention
autograd was off limits because there wasn't enough memory?

But that part is done now. I'm learning PCB design to make the 
project more consolidated.
