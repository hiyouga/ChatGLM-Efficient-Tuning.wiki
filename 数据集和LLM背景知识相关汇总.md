# 如何制作自己的RLHF数据集
参考 https://github.com/hiyouga/ChatGLM-Efficient-Tuning/issues/372

# 如何从大文档中制作自己的SFT数据集
参考 https://github.com/hiyouga/ChatGLM-Efficient-Tuning/issues/376

# SFT, RM, PPO 几个阶段的关系是什么
可以参考 https://github.com/microsoft/DeepSpeed/tree/master/blogs/deepspeed-chat 做进一步的学习
主要关系是SFT是指令学习， 而RM和PPO合在一起用于RLHF的对齐， 先做SFT，再做RM，最后做PPO
![image](https://github.com/hiyouga/ChatGLM-Efficient-Tuning/assets/11713241/44739dfe-5cad-4647-9ab2-f5d38ed17e7e)