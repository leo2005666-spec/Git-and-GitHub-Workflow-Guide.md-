{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "de34951b-e139-442f-98e3-4adee797bb6c",
   "metadata": {},
   "source": [
    "# Git 与 GitHub 工作流完全指南\n",
    "\n",
    "本文档总结了如何将 Jupyter Notebook 等代码文件从本地存储到 GitHub 的完整流程和常见问题解决方案。\n",
    "\n",
    "## 核心流程图\n",
    "\n",
    "```mermaid\n",
    "flowchart TD\n",
    "    subgraph A [预备阶段]\n",
    "        A1[安装 Git & Anaconda]\n",
    "        A2[注册 GitHub]\n",
    "        A3[配置全局用户信息]\n",
    "    end\n",
    "\n",
    "    A --> B\n",
    "\n",
    "    subgraph B [循环流程：每次工作后执行]\n",
    "        direction TB\n",
    "        B1[在Jupyter中编写代码/分析]\n",
    "        B2[保存文件并复制至本地仓库]\n",
    "        B3[执行 Git 三板斧]\n",
    "        \n",
    "        subgraph B3_Detail [Git 三板斧]\n",
    "            direction LR\n",
    "            C1[git add .]\n",
    "            C2[git commit -m “说明”]\n",
    "            C3[git push origin main]\n",
    "        end\n",
    "    end\n",
    "\n",
    "    B3 --> C[在线验证]\n",
    "    C --> D[刷新GitHub仓库页面查看结果]"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "ccb1e11e-75a9-4ded-87d3-04f4200d0983",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "anaconda-ai-2024.04-py310",
   "language": "python",
   "name": "conda-env-anaconda-ai-2024.04-py310-py"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.10.13"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
