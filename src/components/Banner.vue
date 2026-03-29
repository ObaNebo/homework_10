<template>
  <div class="cards-container">
    <div class="banner">
      <img src="@/images/BanFot.jpg" alt="Banner Image" />
      <div class="banner-card">
        <div class="card__disc">
          <div class="content">
            <div class="header">
              <div class="title">Сервис для повседневных дел</div>
              <div class="info">Простая организация времени</div>
            </div>
            <div class="main">
              <div class="text">Подходит для учебы, работы и личных проектов.</div>
            </div>
            <hr>
            <div class="footer">
              <div class="info footer-info">Категории</div>
              <ul class="catigories">
                <li>Учеба</li>
                <li>Работа</li>
                <li>Дом</li>
                <li>Здоровье</li>
              </ul>
              <button>Создать список</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Banner',
}
</script>

<style scoped>
.cards-container {
  display: flex;
  gap: 24px;
  justify-content: center;
  padding: 40px 0;
}
.banner {
  display: flex;
  flex-direction: column;
}
.banner-card {
  max-width: 342px;
  max-height: 282px;
  background-color: white;
  padding: 24px;
  border-bottom-right-radius: 12px;
  border-bottom-left-radius: 12px;
}
img {
  border-top-left-radius: 12px;
  border-top-right-radius: 12px;
}
.title {
  font-weight: 500;
  font-size: 18px;
  color: #000;
}
.header {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.main {
  margin-block: 16px;
}
.info {
  font-weight: 400;
  font-size: 14px;
  color: #181818;
}
.footer-info {
  margin-top: 16px;
}
.text {
  font-weight: 400;
  font-size: 14px;
  color: #666;
}
.footer button {
  border: 1px solid #3c3c43;
  border-radius: 12px;
  padding: 8px 18px;
  background-color: #3C3C43;
  color: white;
  display: flex;
}
.catigories {
  list-style: none;
  padding: 0;
  display: flex;
  gap: 8px;
  margin-block: 8px 16px;
}
.catigories li {
  border: 1px solid #3c3c43;
  border-radius: 100px;
  padding: 8px 12px;
  font-weight: 400;
  font-size: 12px;
  color: #3c3c43;
}
.catigories li:hover {
  color: white;
  background-color: #3C3C43;
  cursor: pointer;
}
</style>
