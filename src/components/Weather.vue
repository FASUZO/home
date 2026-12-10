<template>
  <div class="weather" v-if="weatherData.adCode.city && weatherData.weather.weather">
    <span>{{ weatherData.adCode.city }}&nbsp;</span>
    <span>{{ weatherData.weather.weather }}&nbsp;</span>
    <span>{{ weatherData.weather.temperature }}℃</span>
    <span class="sm-hidden">
      &nbsp;{{
        weatherData.weather.winddirection?.endsWith("风")
          ? weatherData.weather.winddirection
          : weatherData.weather.winddirection + "风"
      }}&nbsp;
    </span>
    <span class="sm-hidden">{{ weatherData.weather.windpower }}&nbsp;级</span>
  </div>
</template>

<script setup>
import { getAdcode, getWeather } from "@/api";

// 高德开发者 Key
const mainKey = import.meta.env.VITE_WEATHER_KEY;

// 天气数据
const weatherData = reactive({
  adCode: {
    city: null, // 城市
    adcode: null, // 城市编码
  },
  weather: {
    weather: null, // 天气现象
    temperature: null, // 实时气温
    winddirection: null, // 风向描述
    windpower: null, // 风力级别
  },
});

// 获取天气数据（高德开放平台）
// 未配置 VITE_WEATHER_KEY 时不发起请求，天气区域整体隐藏
const getWeatherData = () => {
  getAdcode(mainKey)
    .then((res) => {
      weatherData.adCode = {
        city: res.city,
        adcode: res.adcode,
      };
      return getWeather(mainKey, res.adcode);
    })
    .then((res) => {
      const live = res.lives?.[0];
      if (!live) return;
      weatherData.weather = {
        weather: live.weather,
        temperature: live.temperature,
        winddirection: live.winddirection,
        windpower: live.windpower,
      };
    })
    .catch((err) => {
      // 仅记录日志，界面不展示错误文案
      console.error("天气信息获取失败:", err);
    });
};

onMounted(() => {
  if (!mainKey) return;
  getWeatherData();
});
</script>
