# .reverse()

.reverse() 是 JavaScript 数组的方法，用于 原地反转数组（改变原数组）。

1. 语法:
    ```js
    array.reverse()
    ```
    - 返回值：反转后的同一个数组（数组本身）
    - 会修改修改原数组
    - 不会生成新数组

2. 示例：
    ```js
    const arr = [1, 2, 3];
    arr.reverse();

    console.log(arr);  // [3, 2, 1]

    ```



# .slice()

.slice() 是 JavaScript 中 数组和字符串都支持的一个方法，用来 截取一部分内容，返回一个新值（不修改原值）。

1. 语法：

    ```js
    arr.slice(start, end)
    ```

   - start：开始位置（包含）
   - end：结束位置（不包含）
   - 都是可选参数
   - 不会改变原数组
   - 返回一个新数组

2. 示例:

   - 基本使用
       ```js
       const arr = [10, 20, 30, 40, 50];

       arr.slice(1, 3);   // [20, 30]  取索引 1~2
       ```

   - 省略 end
       ```js
       arr.slice(2);   // [30, 40, 50]  从索引 2 一直到末尾
       ```

   - 复制整个数组
       ```js
       const copy = arr.slice();  // 完整复制
       ```

   - 负数索引（从末尾算起）
       ```js
       arr.slice(-2);     // [40, 50]   最后两个
       arr.slice(1, -1);  // [20, 30, 40]  从索引 1 开始（包含 1） 到倒数第 1 个元素结束（不包含倒数第 1 个）
       ```

3. 在字符串中用法类似，但返回的是**新的字符串**

---

# DocumentFragment
DocumentFragment 是一种轻量级的、最小的 DOM 容器节点。
它本质上是一个不属于主 DOM 树的临时容器，可以像普通节点一样存放子节点，但插入页面时不会产生额外的父层级结构。

1. #### 创建方式

    ```js
    const frag = document.createDocumentFragment();
    ```
    创建后，frag 就是一个空的 DOM 容器，你可以往里面 append 元素：
    ```js
    const frag = document.createDocumentFragment();

    for (let i = 0; i < 1000; i++) {
        const div = document.createElement('div');
        div.textContent = i;
        frag.appendChild(div);
    }

    // 插入真正页面
    document.body.appendChild(frag);
    ```

2. ### DocumentFragment 的核心特性

    插入后自身会消失，只留下内部节点
    ```js
    container.appendChild(frag);
    ```
    frag 自己不会成为 DOM 树的一部分；
    只有其中的 子节点 被移动到 container 里。

    因此：

    - 不会产生多余的 wrapper 节点。
    - Fragment 本体最后会变成一个“空壳”。

3. 为什么要用 DocumentFragment？

    性能优化：减少 DOM 回流与重绘

    如果你需要向 DOM 插入大量元素：
    - 不使用 Fragment：
        - 每次 appendChild → 触发浏览器一次 DOM 更新 / 重绘
        - 多次更新 → 卡顿
    - 使用 Fragment：
        - 所有 DOM 操作在离线环境中进行，不触发重绘
        - 最后一次性 append 到页面
        - 浏览器只更新一次 → 性能更高
        - 在构建列表、表格、长列表渲染时特别有用。

4. 典型应用场景

   - 批量渲染大批 DOM 节点
   - 构建虚拟 DOM 结构，之后一次性插入
   - 模板渲染 (template.content)
   - 对一组节点进行排序或重新布局
   - 避免在处理中触发大量重绘
