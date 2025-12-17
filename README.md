<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Bài 5.3 – Layout Web Bootstrap (1 file)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<!-- NAVBAR -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
  <div class="container">
    <a class="navbar-brand" href="#home">MyWebsite</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="menu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#home">Trang chủ</a></li>
        <li class="nav-item"><a class="nav-link" href="#list">Danh sách</a></li>
        <li class="nav-item"><a class="nav-link" href="#detail">Chi tiết</a></li>
      </ul>
    </div>
  </div>
</nav>

<div style="margin-top:70px"></div>

<!-- TRANG CHỦ -->
<section id="home" class="container my-5">
  <div class="row">
    <div class="col-md-8">
      <h2>Trang chủ</h2>
    </div>
    <div class="col-md-4">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">Thông báo</h5>
          <p class="card-text">Giao diện responsive, sử dụng Grid System.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<hr>

<!-- DANH SÁCH -->
<section id="list" class="container my-5">
  <h2 class="mb-4">Danh sách sản phẩm</h2>
  <div class="row">
    <div class="col-md-4">
      <div class="card">
        <img src="https://vanphong-pham.com/wp-content/uploads/2024/07/095.jpg" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Sản phẩm bút bi</h5>
          <p class="card-text">Giá: 100.000đ</p>
          <a href="#detail" class="btn btn-primary">Xem chi tiết</a>
        </div>
      </div>
    </div>
    <div class="col-md-4">
      <div class="card">
        <img src="https://bizweb.dktcdn.net/thumb/1024x1024/100/379/648/products/thuoc-20cm-kim-nguyen-l-1531291409-2.jpg?v=1587721167437" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Sản phẩm thước</h5>
          <p class="card-text">Giá: 15.000đ</p>
          <a href="#detail" class="btn btn-primary">Xem chi tiết</a>
        </div>
      </div>
    </div>

    <div class="col-md-4">
      <div class="card">
        <img src="https://vanphongphamhl.vn/images/products/2024/03/23/large/gom-thien-long-e-011-1_1711166385.jpg" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Sản phẩm gôm</h5>
          <p class="card-text">Giá: 20.000đ</p>
          <a href="#detail" class="btn btn-primary">Xem chi tiết</a>
        </div>
      </div>
    </div>
  </div>
</section>

<hr>


<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>