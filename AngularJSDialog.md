在`shop.mvc/public/js/utils.js`中实现了一个简易的对话框调用程序，可以方便在应用中使用对话框。

#准备工作
在当前页面中，写入一个DIV作为对话框的内容，并设置样式为隐藏，比如：
~~~html
<div class="mark hide" id="create-resume-dialog">
	<div class="delay">
		<div class="dialogBox">
			<h2 class="title">工作经历</h2>
			<div class="msg">
				... 这里是内容 ...
			</div>
			<div class="btnBox">
				<span class="no">取消</span>
				<span class="yes">确认</span>
			</div>
		</div>
	</div>
</div>
~~~
其中`hide`是定义好的隐藏元素的CSS Class，然后我们给这个对话框一个ID为`create-resume-dialog`。其中有些元素的特殊`class`有一定的含义：
* `yes` - 调用确认回调函数
* `no` - 调用取消回调函数
这样就可以在代码中指定它们的回调函数，从而达到使用`javascript`操作对话框的目的。

#显示对话框
通过`xxx.dialog()`可以显示一个对话框，如：
~~~Javascript
	scope.addFigure = function () {
		$("#create-figure-dialog").dialog()
			.appear(function () {
				this.find("input:first").focus();
			})
			.yes(function () {
				var dialog = this;
				context.action("@.figures.createForm", { "name":scope.new_figure })
					.post()
					.success(function (response) {
						dialog.find("input[type='text']").val("");
						
						dialog.close();
					});
			});
	};
~~~
这里的对话框中可以调用几个方法说明如下：
* `appear()` - 在对话框显示的时候会调用，通常在这里会把光标放到第一个输入框
* `disappear()` - 在对话框消失的时候会调用，这里一般可以用来清除对话框的状态
* `yes()` - 点击确认按钮时调用
* `no()` - 点击取消按钮时调用，通常不需要实现
* `close()` - 关闭对话框，如果实现了`yes()`或`no()`回调函数，就需要自己手工调用`close()`方法来关闭对话框

