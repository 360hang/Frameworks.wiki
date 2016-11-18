#上传图片
使用AngularJS上传图片可以分为三步：
* 设置上传控件（input type="file" ...）
* 当控件内容改变时自动上传
* 获取上传结果并显示

##设置上传控件
在input type="file"上设置`onchange`的事件回调为`uploadLoad()`函数，并且绑定数据`photo_file`，以便我们在后面上传用。
~~~html
<input type="file" accept="image/jpeg, image/png" onchange="angular.HHX.scope().uploadPhoto()" ng-model="photo_file"/>
~~~

如上所示，通常需要使用`accept`指定能上传的文件类型。

##自动上传
在上面我们已经设置了上传控件的`onchange`，所以可以在Javascript实现对应的方法来自动上传选定的文件：
~~~javascript
angular.HHX.context(function () {
	var context = this;
	var scope = this.scope();
	...
	scope.photos = [];/** [{ "id":..., "url":... }, ...] **/
	scope.photo_file = null;
	...
	scope.uploadPhoto = function () {
		setTimeout(function () {
			if (scope.photo_file == null) {
				return;
			}
			context.action("@.file.uploadForm", { "file": scope.photo_file })
				.post()
				.success(function (response) {
					...
				});
		}, 0);
	};
}
~~~

在这里的代码中，`@.file.uploadForm`为接受上传文件的PHP实现的程序地址,`file`为要上传的文件控件名，可以根据程序的实现来改变。

另外我们预先定义好`scope.photos`和`scope.photo_file`，以便保存已上传的图片。

##获取上传结果并显示
当上传成功后`success()`函数就会被调用，并把结果当作`response`传入，这时候就可以更新视图了：
~~~javascript
scope.photos.push({
	"id": response.data.id,
	"url": response.data.url
});
scope.update();
~~~

对应的视图：
~~~html
<div class="pics" ng-repeat="photo in photos">
	<img ng-src="{{photo.url}}/200/112"/>

	<a class="close" style="z-index:10" ng-click="deletePhoto(photo.id)">
		<span></span>
	</a>
</div>
~~~

##删除图片
当用户点删除图片时，只需要把对应的图片ID从`scope.photos`删除即可：
~~~javascript
	scope.deletePhoto = function (photoId) {
		var newPhotos = [];
		for (var i = 0; i < scope.photos.length; i ++) {
			if (scope.photos[i].id == photoId) {
				continue;
			}
			newPhotos.push(scope.photos[i]);
		}
		scope.photos = newPhotos;
		scope.update();
	};
~~~

##准备把ID传到后台
通常上传完图片后，需要把上传的图片ID连接后传到后台，可以使用下面代码：
~~~javascript
	scope.submit = function () {
		var photoIds = scope.photos.asArray().collect(function (k, v) {
			return v.id;
		}).join(",");
		...
~~~
