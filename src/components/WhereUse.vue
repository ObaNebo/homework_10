<template>
  <div class="cards-container">
    <div class="whereuse-card">
      <div>
        <div class="whereuse-title">Где можно использовать</div>
        <div class="whereuse-content">
          <div class="description">
            <div class="info">Учёба</div>
            <div class="text">Помогает не пропускать дедлайны.</div>
          </div>
          <hr>
          <ul class="categories">
            <li>Домашка</li>
            <li>Экзамены</li>
            <li>Проекты</li>
            <li>Конспекты</li>
            <li>Курсы</li>
          </ul>
        </div>
        <div class="whereuse-content">
          <div class="description">
            <div class="info">Личные дела</div>
            <div class="text">Упрощает бытовые и повседневные задачи.</div>
          </div>
          <hr>
          <ul class="categories">
            <li>Покупки</li>
            <li>Уборка</li>
            <li>Финансы</li>
            <li>Планы</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WhereUse',
}
</script>

<style>
.cards-container {
  display: flex;
  gap: 24px;
  justify-content: center;
  padding: 40px 0;
}
.whereuse-card {
  background-color: white;
  padding: 24px 16px;
  border-radius: 12px;
  max-width: 508px;
  max-height: 317px;
}
.whereuse-title {
  margin-bottom: 32px;
  font-weight: 500;
  font-size: 18px;
  color: #000;
}
.info {
  font-weight: 400;
  font-size: 14px;
  color: #181818;
}
.text {
  font-weight: 400;
  font-size: 14px;
  color: #666;
}
.description {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}
.categories {
  list-style: none;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  padding: 0;
  margin: 0;
}
.categories li {
  border: 1px solid #3c3c43;
  border-radius: 100px;
  padding: 8px 12px;
  font-weight: 400;
  font-size: 12px;
  color: #3c3c43;
}
.categories li:hover {
  color: white;
  background-color: #3C3C43;
  cursor: pointer;
}
.whereuse-content hr {
  margin: 10px 0 10px;
  border: none;
  border-top: 1px solid #3C3C43;
}
.whereuse-content {
  margin-bottom: 32px;
}
</style>
