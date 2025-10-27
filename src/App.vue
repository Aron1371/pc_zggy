<template>
  <div id="doc-wrap">
    <header
      id="header-wrap"
      class=""
      :style="{
        display: state.isChannel ? 'none' : 'block',
      }"
    >
      <div id="global" class="web"></div>
      <div id="header">
        <div class="web">
          <h1 class="logo">
            <!-- 网站logo图片地址请在本组件"内容配置-网站logo"处填写 -->
            <a href="#/" title="中国钢研科技集团有限公司">
              <!-- 首页显示两个img -->
              <template v-if="isHomePage">
                <img src="./assets/images/logo.png" class="n1" />
                <img src="./assets/images/logo1.png" class="n2" />
              </template>
              <!-- 其他页面显示slogo -->
              <template v-else>
                <span class="slogo">
                  <img
                    src="./assets/images/logo1.png"
                    alt="中国钢研科技集团有限公司"
                  />
                  <em class="logo-txt">中国钢研科技集团有限公司</em>
                </span>
              </template>
            </a>
          </h1>
        </div>
        <div id="mainNav-wrap" style="height: 100px" class="">
          <div id="nav-right">
            <div class="web">
              <button
                type="button"
                class="mn-ctrs-btn"
                id="nav-trigger"
                title=""
                @click="toggleMobileMenu"
              >
                <img src="./assets/images/menu.png" alt="菜单" />
              </button>
            </div>
          </div>
          <!-- menu -->
          <div id="menu-wrap" class="menu-cont">
            <div class="mGnavi">
              <a
                title=""
                class="siteGroup"
                ><span class="iconAll"></span></a
              >
              <a
                title=""
                class="langE"
                ><span class="iconAll"></span></a
              >

              <button type="button" class="btn-close" id="hideAllmenu" @click="closeMobileMenu">
                <img src="./assets/images/backMenu.png" alt="返回" />
              </button>
            </div>
            <nav id="mainNav">
              <div class="depth-wrap">
                <ul class="depth-ul">
                  <li class="level1_list first" seq="1" id="tmn1">
                    <a class="level1_anchor active" href="#/" @click="closeMobileMenu"
                      ><span>首页</span></a
                    >
                  </li>
                  <li class="level1_list" seq="2" id="tmn9">
                    <a class="level1_anchor" href="#/channel" @click="closeMobileMenu"
                      ><span>联系我们</span></a
                    >
                  </li>
                  <li class="level1_list has-sub" seq="3" id="tmn2">
                    <a class="level1_anchor" href="#/about" @click="closeMobileMenu"
                      ><span>关于我们</span></a
                    >
                  </li>
                  <li class="level1_list has-sub" seq="4" id="tmn3">
                    <a class="level1_anchor" href="#/news" @click="closeMobileMenu"><span>新闻中心</span></a>
                  </li>
                </ul>
              </div>
            </nav>
          </div>
          <!-- menu //-->
        </div>
      </div>
    </header>

    <RouterView />

    <footer
      id="footer-wrap"
      :style="{
        display: state.isChannel ? 'none' : 'block',
      }"
    >
      <div class="footer-wr">
        <div class="info-wrap">
          <div class="footer web">
            <div class="ftBox clearfix">
              <div class="flogo">
                <a href=""
                  ><img
                    src="./assets/images/83445B602A3D4CFEDBB0C98081F_F8E95FB3_166B.png?e=.png"
                    vsbhref="vurl"
                    vurl="/_vsl/155F683445B602A3D4CFEDBB0C98081F/F8E95FB3/166B?e=.png"
                    vheight=""
                    vwidth=""
                    orisrc="/__local/1/55/F6/83445B602A3D4CFEDBB0C98081F_F8E95FB3_166B.png"
                    class="img_vsb_content"
                /></a>
                <div class="add-wrap">
                  <p>地址 ：北京市海淀区学院南路76号</p>
                  <p>联系电话 ：010-62182602</p>
                  <p>邮政编码 ：100081</p>
                  <p>邮箱：cisri@cisri.cn</p>
                </div>
              </div>
            </div>
            <ul class="service-list clearfix">
              <li>
                <a href="gywm/jtjj.htm">关于我们</a>
                <ul>
                  <li><a href="gywm/jtjj.htm">集团简介</a></li>
                  <li><a href="gywm/qyzl.htm">企业战略</a></li>
                  <li><a href="gywm/gltd1/dsh.htm">管理团队</a></li>
                  <li><a href="gywm/zzjg.htm">组织机构</a></li>
                  <li><a href="gywm/qywh.htm">企业文化</a></li>
                  <li><a href="gywm/zdsx.htm">重大事项</a></li>
                </ul>
              </li>
              <li>
                <a href="xwzx/jtxw.htm">新闻中心</a>
                <ul>
                  <li><a>集团新闻</a></li>
                  <li><a>领导动态</a></li>
                  <li><a>国资要闻</a></li>
                  <li><a>子企业动态</a></li>
                  <li><a>专题专栏</a></li>
                </ul>
              </li>
              <li>
                <a>科技创新</a>
                <ul>
                  <li><a>科技总览</a></li>
                  <li><a>科技资讯</a></li>
                  <li><a>技术领域</a></li>
                  <li><a>科技平台</a></li>
                  <li><a>科技成果</a></li>
                  <li><a>科技政策</a></li>
                </ul>
              </li>
              <li>
                <a>产品与服务</a>
                <ul>
                  <li><a>材料研发与应用服务</a></li>
                  <li><a>材料及制品</a></li>
                  <li>
                    <a>材料表征、评价与仪器</a>
                  </li>
                  <li><a>材料加工服务与装备</a></li>
                  <li>
                    <a>冶金流程工艺技术服务</a>
                  </li>
                  <li><a>工程与自动化产品</a></li>
                </ul>
              </li>
            </ul>
          </div>
        </div>
      </div>
      <div class="copyright">
        <div class="web">
          <span>版权所有 © 2022-2023 中国钢研科技集团有限公司 版权所有</span>
          <span
            ><a
              ><i><img src="./assets/images/pic.png" alt="" /></i
              >京公网安备110401000018号</a
            ></span
          >
          <span
            ><a
              href="https://beian.miit.gov.cn/#/Integrated/index"
              target="_blank"
              >京ICP备05035060号</a
            ></span
          >
          <ul class="fr">
            <li>
              <a
                href="other/RSSdy.htm"
                title=""
                onclick='_addDynClicks("wburl", 1882522405, 75423)'
                >RSS订阅</a
              >
            </li>
            <li>
              <a
                href="other/flsm.htm"
                title=""
                onclick='_addDynClicks("wburl", 1882522405, 75407)'
                >法律声明</a
              >
            </li>
            <li>
              <a
                href="other/yszc.htm"
                title=""
                onclick='_addDynClicks("wburl", 1882522405, 75408)'
                >隐私政策</a
              >
            </li>
            <li>
              <a
                href="other/wyjb.htm"
                title=""
                onclick='_addDynClicks("wburl", 1882522405, 75424)'
                >我要举报</a
              >
            </li>
            <li>
              <a
                href="other/cjwt.htm"
                title=""
                onclick='_addDynClicks("wburl", 1882522405, 75425)'
                >常见问题</a
              >
            </li>
            <li>
              <a
                href="other/wzdt.htm"
                title=""
                onclick='_addDynClicks("wburl", 1882522405, 75410)'
                >网站地图</a
              >
            </li>
          </ul>
        </div>
      </div>
    </footer>
    <div class="body-slider-ovclick" style="left: -300px; display: none;" @click="handleOverlayClick"></div>
  </div>
</template>
<script setup>
import { reactive, watch, onMounted, onUnmounted, ref } from "vue";
import { useRoute } from "vue-router";
import config from "./config";

const state = reactive({
  isChannel: false,
});

// 导航菜单展开状态
const isNavOpen = ref(false);

// 关于我们下拉菜单展开状态
const isAboutDropdownOpen = ref(false);

// 切换导航菜单
const toggleNav = () => {
  isNavOpen.value = !isNavOpen.value;
};

// 关闭导航菜单
const closeNav = () => {
  isNavOpen.value = false;
};

// 切换关于我们下拉菜单
const toggleAboutDropdown = (event) => {
  // 在移动端，阻止默认的链接跳转行为
  if (window.innerWidth <= 767) {
    event.preventDefault();
    isAboutDropdownOpen.value = !isAboutDropdownOpen.value;
  }
};

// 关闭关于我们下拉菜单
const closeAboutDropdown = () => {
  isAboutDropdownOpen.value = false;
};

const route = useRoute();

// 判断是否为首页
const isHomePage = ref(route.path === "/index");

// 切换手机端导航栏
const toggleMobileMenu = () => {
  const menuCont = document.querySelector('.menu-cont');
  const overlay = document.querySelector('.body-slider-ovclick');
  
  if (menuCont) {
    menuCont.classList.toggle('open');
  }
  
  if (overlay) {
    if (menuCont && menuCont.classList.contains('open')) {
      overlay.style.display = 'block';
    } else {
      overlay.style.display = 'none';
    }
  }
};

// 关闭手机端导航栏
const closeMobileMenu = () => {
  const menuCont = document.querySelector('.menu-cont');
  const overlay = document.querySelector('.body-slider-ovclick');
  
  if (menuCont) {
    menuCont.classList.remove('open');
  }
  
  if (overlay) {
    overlay.style.display = 'none';
  }
};

// 点击蒙层关闭菜单（阻止事件冒泡）
const handleOverlayClick = (event) => {
  event.preventDefault();
  event.stopPropagation();
  closeMobileMenu();
};

// 更新导航菜单激活状态
const updateNavActiveState = () => {
  const navLinks = document.querySelectorAll("#mainNav .level1_anchor");

  navLinks.forEach((link) => {
    const href = link.getAttribute("href");
    const currentPath = route.path;

    // 移除所有active类
    link.classList.remove("active");

    // 根据当前路由添加active类
    if (
      href === currentPath ||
      (currentPath === "/index" && href === "#/") ||
      (currentPath === "/channel" && href === "#/channel") ||
      (currentPath === "/about" && href === "#/about") ||
      (currentPath === "/news" && href === "#/news")
    ) {
      link.classList.add("active");
    }
  });
};

// 动态加载Header和Footer首页专用CSS
const loadHeaderFooterHomeCSS = () => {
  // 检查是否已经加载过
  if (document.querySelector('link[id="header-footer-home-css"]')) {
    return;
  }

  const link = document.createElement("link");
  link.rel = "stylesheet";
  link.href = "./src/assets/css/header-footer-home.css";
  link.id = "header-footer-home-css";
  document.head.appendChild(link);
};

const removeHeaderFooterHomeCSS = () => {
  const existingLink = document.querySelector('link[id="header-footer-home-css"]');
  if (existingLink) {
    existingLink.remove();
  }
};

       watch(
         () => route.fullPath,
         (newPath, oldPath) => {
           if (newPath == "/channel") {
             state.isChannel = true;
           } else {
             state.isChannel = false;
           }
           
           // 更新首页判断
           const wasHomePage = isHomePage.value;
           isHomePage.value = newPath === "/index";
           
           // 根据首页状态动态加载/移除Header和Footer首页专用CSS
           if (isHomePage.value && !wasHomePage) {
             // 从其他页面进入首页，加载Header和Footer首页专用CSS
             loadHeaderFooterHomeCSS();
           } else if (!isHomePage.value && wasHomePage) {
             // 从首页离开到其他页面，移除Header和Footer首页专用CSS
             removeHeaderFooterHomeCSS();
           }
           
           // 更新body的data-route属性，用于CSS选择器
           document.body.setAttribute('data-route', newPath);
           
           // 更新导航菜单激活状态
           updateNavActiveState();
         }
       );

onMounted(() => {
  document.title = config.TITLE;

  // 设置初始的data-route属性
  document.body.setAttribute('data-route', route.path);

  // 如果是首页，加载Header和Footer首页专用CSS
  if (isHomePage.value) {
    loadHeaderFooterHomeCSS();
  }

  // 初始化导航菜单激活状态
  updateNavActiveState();

  // 添加滚动监听器
  const handleScroll = () => {
    const scrollTop = window.pageYOffset || document.documentElement.scrollTop;
    const header = document.getElementById("header-wrap");
    const docWrap = document.getElementById("doc-wrap");

    if (scrollTop > 100) {
      // 滚动距离超过100px时添加fixed-nav类
      header?.classList.add("fixed-nav");
      docWrap?.classList.add("fixed-nav");
    } else {
      header?.classList.remove("fixed-nav");
      docWrap?.classList.remove("fixed-nav");
    }
  };

  // 监听滚动事件
  window.addEventListener("scroll", handleScroll);

  // 组件卸载时移除监听器
  onUnmounted(() => {
    window.removeEventListener("scroll", handleScroll);
  });
});
</script>

<style scoped>
a:hover {
  cursor: pointer;
}

/* 菜单按钮图片图标样式 */
#nav-trigger {
  border: none;
  outline: none;
  background: none;
  padding: 0;
  cursor: pointer;
}

#nav-trigger:focus {
  outline: none;
  box-shadow: none;
}

#nav-trigger img {
  width: 24px;
  height: 24px;
  transition: opacity 0.3s ease;
}

#nav-trigger:hover img {
  opacity: 0.8;
}

/* 移除关闭按钮的激活放大效果 */
#hideAllmenu {
  border: none;
  outline: none;
  background: none;
  padding: 0;
  cursor: pointer;
}

#hideAllmenu:active {
  transform: none;
  scale: 1;
}

#hideAllmenu:active img {
  transform: none;
  scale: 1;
}

#hideAllmenu img {
  width: 24px;
  height: 24px;
  transition: opacity 0.3s ease;
}

#hideAllmenu:hover img {
  opacity: 0.8;
}
</style>
