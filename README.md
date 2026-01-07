基于python+Django停车管理带车牌识别(LPR)系统
@[toc]
以下文字及代码仅供参考。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/975afbe4d1274ceea45c1c72c825769e.png)

1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c91730871eb84ac7a6890e0b8b9e01dc.png)


开发工具：idea + vscode

、![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eb4b4219ed384e9da1b76809fcd5494d.png)
构建一个基于Python和Django的停车管理系统，包括车牌识别（LPR）功能，是一个涉及多个模块和组件的综合性项目。

关键代码示例


### 1. 环境配置

确保安装了必要的库：

```bash
pip install django djangorestframework pillow opencv-python easyocr
```

### 2. 创建Django项目和应用

创建一个新的Django项目和应用：

```bash
django-admin startproject parking_management
cd parking_management
python manage.py startapp parking_app
```

### 3. 数据库设计

定义模型类来表示数据库表。

```python
# parking_app/models.py
from django.db import models

class ParkingSpot(models.Model):
    spot_number = models.CharField(max_length=10)
    status = models.CharField(max_length=20, choices=[('available', 'Available'), ('occupied', 'Occupied')])
    region = models.CharField(max_length=50)
    location = models.CharField(max_length=100)
    hourly_price = models.DecimalField(max_digits=5, decimal_places=2)
    min_hourly_price = models.DecimalField(max_digits=5, decimal_places=2)

class Vehicle(models.Model):
    license_plate = models.CharField(max_length=20)
    entry_time = models.DateTimeField(auto_now_add=True)
    exit_time = models.DateTimeField(null=True, blank=True)
    parking_spot = models.ForeignKey(ParkingSpot, on_delete=models.CASCADE)

class User(models.Model):
    username = models.CharField(max_length=50)
    password = models.CharField(max_length=100)
    email = models.EmailField()

class Announcement(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    publish_date = models.DateTimeField(auto_now_add=True)
```

### 4. 车牌识别功能

使用`easyocr`进行车牌识别。

```python
# parking_app/views.py
import easyocr
from django.http import JsonResponse

def recognize_license_plate(request):
    if request.method == 'POST':
        image = request.FILES['image']
        reader = easyocr.Reader(['en'])
        result = reader.readtext(image)
        license_plate = result[0][1] if result else ''
        return JsonResponse({'license_plate': license_plate})
```

### 5. 前台页面

创建前台页面模板。

```html
<!-- templates/parking_app/index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Parking Management System</title>
</head>
<body>
    <h1>System Homepage</h1>
    <a href="{% url 'parking_spots' %}">Parking Spots</a>
    <a href="{% url 'announcements' %}">Announcements</a>
    <a href="{% url 'contact' %}">Contact Us</a>
</body>
</html>
```

### 6. 后台管理

创建后台管理页面模板。

```html
<!-- templates/admin/index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Admin Dashboard</title>
</head>
<body>
    <h1>Admin Dashboard</h1>
    <a href="{% url 'user_management' %}">User Management</a>
    <a href="{% url 'vehicle_management' %}">Vehicle Management</a>
    <a href="{% url 'entry_management' %}">Entry Management</a>
    <a href="{% url 'exit_management' %}">Exit Management</a>
    <a href="{% url 'system_management' %}">System Management</a>
    <a href="{% url 'personal_center' %}">Personal Center</a>
</body>
</html>
```

### 7. URL配置

配置URL路由。

```python
# parking_management/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('parking_app.urls')),
]
```

### 8. 视图函数

编写视图函数处理请求。

```python
# parking_app/views.py
from django.shortcuts import render

def index(request):
    return render(request, 'parking_app/index.html')

def parking_spots(request):
    spots = ParkingSpot.objects.all()
    return render(request, 'parking_app/parking_spots.html', {'spots': spots})

def announcements(request):
    announcements = Announcement.objects.all()
    return render(request, 'parking_app/announcements.html', {'announcements': announcements})

def contact(request):
    return render(request, 'parking_app/contact.html')
```

### 9. 运行项目

启动Django开发服务器并访问项目。

```bash
python manage.py runserver
```

仅供参考。关键代码

