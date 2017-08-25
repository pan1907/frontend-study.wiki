### Task01
- 对于有多个选项的表单，将控件放进label范围内将会影响到所有的选项，只能放到label外。

在最后表格的部分，我遵守[HTML coding spec](https://github.com/ecomfe/spec/blob/master/html-style-guide.md#user-content-31-doctype) 的6.1部分推荐的方法：
<br>
`<label><input type="checkbox" name="confirm" value="on"> 我已确认上述条款</label>`

尝试将控件放到`<label></label>`里面：
```
<label>爱好：
    <input type="checkbox" name="cb1" value="1">运动
    <input type="checkbox" name="cb2" value="2">科学
    <input type="checkbox" name="cb3" value="3">艺术
</label>
```
结果发现“运动”、“科学”与“艺术”也被label影响到，导致我鼠标点击“科学”或者“艺术”的字符时，“运动”的选项都会被勾选。

换成另外一种方法将控件放到label外面就不会有类似情况：
```
<label>爱好：</label>
    <input type="checkbox" name="cb1" value="1">运动
    <input type="checkbox" name="cb2" value="2">科学
    <input type="checkbox" name="cb3" value="3">艺术
```
但是这种方法需要将id加上:
```
<label for="sports">爱好：</label>
    <input type="checkbox" name="cb1" value="1" id="sports">运动
    <input type="checkbox" name="cb2" value="2" id="sports">科学
    <input type="checkbox" name="cb3" value="3" id="sports">艺术
```