<template>
  <div v-if="siteLinks[0]" class="links">
    <div class="line">
      <Icon size="20">
        <Link />
      </Icon>
      <span class="title">网站列表</span>
    </div>
    <!-- 网站列表 -->
    <Swiper
      v-if="siteLinks[0]"
      :modules="[Pagination, Mousewheel]"
      :slides-per-view="1"
      :space-between="40"
      :pagination="{
        el: '.swiper-pagination',
        clickable: true,
        bulletElement: 'div',
      }"
      :mousewheel="true"
    >
      <SwiperSlide v-for="site in siteLinksList" :key="site">
        <el-row class="link-all" :gutter="20">
          <el-col v-for="(item, index) in site" :span="8" :key="item.link">
            <a
              class="item cards"
              :style="index < 3 ? 'margin-bottom: 20px' : null"
              :href="item.link"
              target="_blank"
              rel="noopener noreferrer nofollow"
            >
              <Icon size="26">
                <component :is="siteIcon[item.icon]" />
              </Icon>
              <!-- 悬停时名称上滑退出，简介从下方补位（同一格叠放，尺寸取两者较大值，不产生回流） -->
              <span class="label">
                <span class="name text-hidden">{{ item.name }}</span>
                <span class="desc">{{ item.desc }}</span>
              </span>
            </a>
          </el-col>
        </el-row>
      </SwiperSlide>
      <div class="swiper-pagination" />
    </Swiper>
  </div>
</template>

<script setup>
import { Icon } from "@vicons/utils";
// 可前往 https://www.xicons.org 自行挑选并在此处引入
import { Link, Compass, Code, Database, Cloud, Images } from "@vicons/fa"; // 注意使用正确的类别
import { Swiper, SwiperSlide } from "swiper/vue";
import { Pagination, Mousewheel } from "swiper";
import siteLinks from "@/assets/siteLinks.json";
import "swiper/scss";
import "swiper/scss/pagination";

// 计算网站链接
const siteLinksList = computed(() => {
  const result = [];
  for (let i = 0; i < siteLinks.length; i += 6) {
    const subArr = siteLinks.slice(i, i + 6);
    result.push(subArr);
  }
  return result;
});

// 网站链接图标
const siteIcon = {
  Compass,
  Code,
  Database,
  Cloud,
  Images,
};

// 链接跳转由 <a href> 原生处理（见模板），保留 rel="noopener noreferrer nofollow"

onMounted(() => {
  console.log(siteLinks);
});
</script>

<style lang="scss" scoped>
.links {
  .line {
    margin: 2rem 0.25rem 1rem;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    animation: fade 0.5s;
    .title {
      margin-left: 8px;
      font-size: 1.15rem;
      text-shadow: 0 0 5px #00000050;
    }
  }
  .swiper {
    left: -10px;
    width: calc(100% + 20px);
    padding: 5px 10px 0;
    z-index: 0;
    .swiper-slide {
      height: 100%;
    }
    .swiper-pagination {
      position: static;
      margin-top: 4px;
      :deep(.swiper-pagination-bullet) {
        background-color: #fff;
        width: 18px;
        height: 4px;
        border-radius: 4px;
        transition: opacity 0.3s;
        &:hover {
          opacity: 1;
        }
      }
    }
  }
  .link-all {
    height: 220px;
    .item {
      height: 100px;
      width: 100%;
      display: flex;
      align-items: center;
      flex-direction: row;
      justify-content: center;
      padding: 0 10px;
      overflow: hidden; // 裁掉位移余量，文字从卡片内上滑而非溢出到相邻卡片
      animation: fade 0.5s;

      // 逐条写出属性名，不用 transition: all
      transition:
        transform 160ms var(--ease-out),
        background-color 160ms var(--ease-out);

      // 只动卡片本体；文字互换的规则放到 .label 之后，靠选择器多一层压过基础态
      &:hover {
        transform: scale(1.02);
        background: rgb(0 0 0 / 40%);
      }

      &:active {
        transform: scale(1);
      }

      .label {
        // 名称与简介叠在同一格：格子尺寸始终取两者较大值，悬停不引起回流
        display: grid;
        min-width: 0;
        margin-left: 8px;

        .name,
        .desc {
          grid-area: 1 / 1;
          align-self: center;
          justify-self: center; // 两者宽度不同，横向各自居中，视觉上仍是一组
          transition:
            transform 160ms var(--ease-out),
            opacity 160ms var(--ease-out);
        }

        .name {
          font-size: 1.1rem;
          max-width: 100%;
        }

        // 简介默认下移 110% 自身高度并透明，由 hover 上滑补位
        .desc {
          max-width: 11em;
          font-size: 0.78rem;
          line-height: 1.5;
          text-align: center;
          opacity: 0;
          transform: translateY(110%);
          display: -webkit-box;
          -webkit-line-clamp: 2;
          -webkit-box-orient: vertical;
          overflow: hidden;
        }
      }

      // 悬停：名称上滑退出，简介上滑补位。
      // 选择器比基础态多一层 .label，否则同为 5 个类、被基础态的 110% 位移反压。
      @media (hover: hover) and (pointer: fine) {
        &:hover .label {
          .name {
            opacity: 0;
            transform: translateY(-110%);
          }
          .desc {
            opacity: 1;
            transform: translateY(0);
          }
        }
      }

      // 窄于 820px 时图标与文字并排会把简介压成一行五六个字，改为竖排
      @media (max-width: 820px) {
        flex-direction: column;
        .label {
          margin-left: 0;
          margin-top: 8px;
        }
      }

      // 721–820：原设计在此区间隐藏名称，由简介常驻顶替，避免只剩图标无从辨认
      @media (min-width: 720px) and (max-width: 820px) {
        .name {
          display: none;
        }
        .label .desc {
          grid-area: 2 / 1;
          opacity: 1;
          transform: none;
        }
      }

      // 720px 以下卡片只有 80px 高，放两行文字会挤掉呼吸感，只保留名称
      @media (max-width: 720px) {
        height: 80px;
        .label .desc {
          display: none;
        }
      }

      @media (max-width: 460px) {
        .label .name {
          font-size: 1rem;
        }
      }
    }
    @media (max-width: 720px) {
      height: 180px;
    }
  }

  // 触屏没有 hover：宽屏下把简介常驻在名称下方分两行
  @media (hover: none) and (min-width: 821px) {
    .link-all .item .label {
      .name {
        grid-area: 1 / 1;
      }
      .desc {
        grid-area: 2 / 1;
        opacity: 1;
        transform: none;
        transition: none;
        font-size: 0.74rem;
        -webkit-line-clamp: 1;
      }
    }
  }

  // 减弱动效：只保留淡入淡出，去掉位移。
  // 必须连 :hover .label 一起写，否则被上面 6 个类的悬停规则压过。
  @media (prefers-reduced-motion: reduce) {
    .link-all .item .label {
      .name,
      .desc {
        transition: opacity 160ms var(--ease-out);
        transform: none;
      }
    }
    .link-all .item:hover .label {
      .name,
      .desc {
        transform: none;
      }
    }
  }
}
</style>
