- footer 
1+2， 右侧 地图

要在子网页中写一些内容并在主网页中全部显示，可以使用JavaScript来动态加载子网页的内容到主网页。以下是一个简单的示例：

<!-- subpage1.html -->
<div id="content1">
<h2>子网页1的标题</h2>
<p>这是子网页1的内容。</p>
</div>

<!-- subpage2.html -->
<div id="content2">
<h2>子网页2的标题</h2>
<p>这是子网页2的内容。</p>
</div>

<!-- index.html -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>主网页</title>
<script>
function loadContent(url, elementId) {
fetch(url)
.then(response => response.text())
.then(data => {
document.getElementById(elementId).innerHTML = data;
})
.catch(error => console.error('Error loading content:', error));
}

window.onload = function() {
loadContent('subpage1.html', 'subpage1');
loadContent('subpage2.html', 'subpage2');
};
</script>
</head>
<body>
<div id="subpage1"></div>
<div id="subpage2"></div>
</body>
</html>

这样，当主网页加载时，它会自动从子网页中获取内容并显示在指定的 div 元素中。