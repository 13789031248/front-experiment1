<template>
  <body class="bg-slate-900 min-h-screen py-12 px-4 m-0 font-sans">
    <div class="max-w-xl mx-auto bg-slate-800/70 rounded-2xl border border-slate-700 p-8 shadow-xl">

      <!-- 头像 -->
      <div class="w-28 h-28 mx-auto rounded-full bg-gradient-to-br from-blue-500 to-cyan-400 flex items-center justify-center text-white text-3xl font-bold mb-6">
        李
      </div>

      <h1 class="text-center text-white text-3xl font-bold mb-8">个人信息页</h1>

      <!-- 信息区块 -->
      <div class="space-y-4 mb-8">
        <div class="p-4 bg-slate-700/50 rounded-xl">
          <p class="text-cyan-400 text-sm mb-1">姓名</p>
          <p class="text-white text-lg">李木子</p>
        </div>
        <div class="p-4 bg-slate-700/50 rounded-xl">
          <p class="text-cyan-400 text-sm mb-1">学号</p>
          <p class="text-white text-lg">202440280117</p>
        </div>
        <div class="p-4 bg-slate-700/50 rounded-xl">
          <p class="text-cyan-400 text-sm mb-1">专业班级</p>
          <p class="text-white text-lg">互联网24-3</p>
        </div>
      </div>

      <!-- 个人简介 -->
      <div class="p-4 bg-slate-700/50 rounded-xl mb-8">
        <p class="text-cyan-400 text-sm mb-2">个人简介</p>
        <p class="text-gray-200 leading-relaxed">
          热爱前端，认真学习Vue3、响应式布局、组件化开发，努力完成实验任务。
        </p>
      </div>

      <!-- 技能 -->
      <div class="space-y-4">
        <p class="text-cyan-400 text-sm font-medium">技能</p>

        <div>
          <p class="text-gray-300 mb-1">HTML/CSS</p>
          <div class="w-full h-2 bg-slate-700 rounded-full">
            <div class="h-full bg-gradient-to-r from-blue-500 to-cyan-400 w-[85%] rounded-full"></div>
          </div>
        </div>

        <div>
          <p class="text-gray-300 mb-1">JavaScript</p>
          <div class="w-full h-2 bg-slate-700 rounded-full">
            <div class="h-full bg-gradient-to-r from-blue-500 to-cyan-400 w-[75%] rounded-full"></div>
          </div>
        </div>

        <div>
          <p class="text-gray-300 mb-1">Vue3</p>
          <div class="w-full h-2 bg-slate-700 rounded-full">
            <div class="h-full bg-gradient-to-r from-blue-500 to-cyan-400 w-[70%] rounded-full"></div>
          </div>
        </div>
      </div>

      <p class="text-center text-slate-500 mt-10 text-sm">
        前端框架技术 · 实验1 · Supabase风格
      </p>
    </div>
  </body>
</template>

<script setup>
</script>