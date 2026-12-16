# this is bulu 
# 当你看到了这行字，说明你已经正在观看这行字。
# 我在 GitHub 上主要关注大模型推理服务、KV 缓存底层机制，以及多智能体评测系统。
# (Mostly interested in LLM serving, KV cache internals, and multi-agent evaluation systems.)
def think(prompt: str) -> str:
    if prompt in kv_cache:
        return "already thought about this"
    return "prefilling..."
    
67676767676767676767676767676767
