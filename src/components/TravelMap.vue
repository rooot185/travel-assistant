<template>
  <div class="travel-map">
    <div ref="mapContainer" class="map-container"></div>
    <div class="map-legend">
      <div class="legend-item">
        <div class="legend-icon hotel"></div>
        <span>住宿</span>
      </div>
      <div class="legend-item">
        <div class="legend-icon attraction"></div>
        <span>景点</span>
      </div>
      <div class="legend-item">
        <div class="legend-icon restaurant"></div>
        <span>餐厅</span>
      </div>
      <div class="legend-item">
        <div class="legend-icon transport"></div>
        <span>交通</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'

const props = defineProps({
  plan: {
    type: Object,
    default: () => ({})
  }
})

const mapContainer = ref(null)

onMounted(() => {
  initializeMap()
})

watch(() => props.plan, (newPlan) => {
  if (newPlan && Object.keys(newPlan).length > 0) {
    updateMapWithPlan(newPlan)
  }
}, { deep: true })

const initializeMap = () => {
  // 模拟地图初始化
  // 实际项目中这里会集成真实的地图服务
  console.log('初始化地图容器')
}

const updateMapWithPlan = (plan) => {
  // 模拟根据旅行计划更新地图标记
  console.log('更新地图标记:', plan)

  // 这里应该集成真实的地图服务，如高德地图、百度地图或L7
  // 根据plan中的地点信息添加标记、路线等
}

// 模拟地图数据
const mockMapData = {
  hotels: [
    { name: '酒店A', lat: 39.9042, lng: 116.4074, type: 'hotel' },
    { name: '酒店B', lat: 39.9142, lng: 116.4174, type: 'hotel' }
  ],
  attractions: [
    { name: '景点A', lat: 39.9242, lng: 116.4274, type: 'attraction' },
    { name: '景点B', lat: 39.9342, lng: 116.4374, type: 'attraction' }
  ],
  restaurants: [
    { name: '餐厅A', lat: 39.9442, lng: 116.4474, type: 'restaurant' },
    { name: '餐厅B', lat: 39.9542, lng: 116.4574, type: 'restaurant' }
  ]
}
</script>

<style scoped>
.travel-map {
  position: relative;
  height: 100%;
  border-radius: 8px;
  overflow: hidden;
}

.map-container {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 18px;
  font-weight: 500;
}

.map-container::before {
  content: '地图区域 - 集成真实地图服务';
}

.map-legend {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: rgba(255, 255, 255, 0.9);
  padding: 12px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  display: flex;
  gap: 16px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: #333;
}

.legend-icon {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.legend-icon.hotel {
  background-color: #ff6b6b;
}

.legend-icon.attraction {
  background-color: #4ecdc4;
}

.legend-icon.restaurant {
  background-color: #45b7d1;
}

.legend-icon.transport {
  background-color: #96ceb4;
}
</style>