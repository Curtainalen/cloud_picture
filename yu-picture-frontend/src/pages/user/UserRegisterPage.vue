<template>
  <div id="userRegisterPage" class="background-wrapper">
    <canvas ref="bgCanvas" class="bg-canvas"></canvas>

    <div class="register-card">
      <div class="logo-row">
        <div class="logo-box">
          <svg viewBox="0 0 18 18" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="2" y="2" width="6" height="6" rx="1.5" fill="white" opacity="0.95"/>
            <rect x="10" y="2" width="6" height="6" rx="1.5" fill="white" opacity="0.6"/>
            <rect x="2" y="10" width="6" height="6" rx="1.5" fill="white" opacity="0.6"/>
            <rect x="10" y="10" width="6" height="6" rx="1.5" fill="white" opacity="0.95"/>
          </svg>
        </div>
        <h2 class="title">智能协同云图库平台</h2>
      </div>
      <div class="desc">ENTERPRISE CLOUD GALLERY</div>

      <a-form :model="formState" name="basic" autocomplete="off" @finish="handleSubmit">
        <a-form-item name="userAccount" :rules="[{ required: true, message: '请输入账号' }]">
          <a-input v-model:value="formState.userAccount" placeholder="请输入账号" size="large" />
        </a-form-item>

        <a-form-item
          name="userPassword"
          :rules="[
            { required: true, message: '请输入密码' },
            { min: 8, message: '密码长度不能小于 8 位' },
          ]"
        >
          <a-input-password v-model:value="formState.userPassword" placeholder="请输入密码" size="large" />
        </a-form-item>

        <a-form-item
          name="checkPassword"
          :rules="[
            { required: true, message: '请输入确认密码' },
            { min: 8, message: '确认密码长度不能小于 8 位' },
          ]"
        >
          <a-input-password v-model:value="formState.checkPassword" placeholder="请输入确认密码" size="large" />
        </a-form-item>

        <div class="tips">
          已有账号？
          <RouterLink to="/user/login">去登录</RouterLink>
        </div>

        <a-form-item>
          <a-button type="primary" html-type="submit" style="width: 100%" size="large" class="register-btn">
            注 册
          </a-button>
        </a-form-item>
      </a-form>

      <div class="footer-text">© 智能协同云图库 · 安全加密传输</div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref, onMounted, onBeforeUnmount } from 'vue'
import { userRegisterUsingPost } from '@/api/userController.ts'
import { message } from 'ant-design-vue'
import router from '@/router'

// ───────── 表单逻辑 ─────────
const formState = reactive<API.UserRegisterRequest>({
  userAccount: '',
  userPassword: '',
  checkPassword: '',
})

const handleSubmit = async (values: any) => {
  if (values.userPassword !== values.checkPassword) {
    message.error('两次输入的密码不一致')
    return
  }
  const res = await userRegisterUsingPost(values)
  if (res.data.code === 0 && res.data.data) {
    message.success('注册成功')
    router.push({ path: '/user/login', replace: true })
  } else {
    message.error('注册失败，' + res.data.message)
  }
}

// ───────── 背景动画 ─────────
const bgCanvas = ref<HTMLCanvasElement | null>(null)
let rafId = 0

onMounted(() => {
  const canvas = bgCanvas.value!
  const ctx = canvas.getContext('2d')!
  let W = 0, H = 0, t = 0

  // 浅色粒子颜色盘
  const COLS = ['#93c5fd', '#a5b4fc', '#c4b5fd', '#67e8f9', '#86efac', '#fca5a5']

  // 粒子
  const particles = Array.from({ length: 80 }, () => ({
    x: Math.random() * 1400,
    y: Math.random() * 900,
    r: Math.random() * 2 + 0.5,
    vx: (Math.random() - 0.5) * 0.2,
    vy: (Math.random() - 0.5) * 0.2,
    color: COLS[Math.floor(Math.random() * COLS.length)],
    alpha: Math.random() * 0.45 + 0.15,
  }))

  // 柔光球
  const orbs = [
    { x: 0.12, y: 0.25, r: 220, color: '#bfdbfe', a: 0.55, s: 0.0003,  ph: 0 },
    { x: 0.85, y: 0.70, r: 260, color: '#ddd6fe', a: 0.45, s: 0.00025, ph: 2 },
    { x: 0.50, y: 0.05, r: 190, color: '#bae6fd', a: 0.40, s: 0.0004,  ph: 4 },
    { x: 0.75, y: 0.15, r: 150, color: '#e0e7ff', a: 0.35, s: 0.0005,  ph: 1 },
    { x: 0.25, y: 0.85, r: 180, color: '#bbf7d0', a: 0.30, s: 0.00035, ph: 3 },
    { x: 0.60, y: 0.60, r: 130, color: '#fecdd3', a: 0.25, s: 0.0006,  ph: 5 },
  ]

  const hexA = (hex: string, a: number) => {
    const r = parseInt(hex.slice(1, 3), 16)
    const g = parseInt(hex.slice(3, 5), 16)
    const b = parseInt(hex.slice(5, 7), 16)
    return `rgba(${r},${g},${b},${a})`
  }

  const resize = () => {
    W = canvas.width = window.innerWidth
    H = canvas.height = window.innerHeight
  }
  resize()
  window.addEventListener('resize', resize)

  const draw = () => {
    t++
    ctx.clearRect(0, 0, W, H)

    // 1. 浅色渐变底色
    const bg = ctx.createLinearGradient(0, 0, W, H)
    bg.addColorStop(0,    '#f0f6ff')
    bg.addColorStop(0.4,  '#eef2ff')
    bg.addColorStop(0.75, '#f5f3ff')
    bg.addColorStop(1,    '#f0f9ff')
    ctx.fillStyle = bg
    ctx.fillRect(0, 0, W, H)

    // 2. 圆点网格
    for (let gx = 0; gx < W; gx += 36) {
      for (let gy = 0; gy < H; gy += 36) {
        ctx.beginPath()
        ctx.arc(gx, gy, 1, 0, Math.PI * 2)
        ctx.fillStyle = 'rgba(148,180,240,0.22)'
        ctx.fill()
      }
    }

    // 3. 浮动柔光球
    for (const o of orbs) {
      const ox = o.x * W + Math.sin(t * o.s + o.ph) * 35
      const oy = o.y * H + Math.cos(t * o.s * 0.8 + o.ph) * 22
      const g = ctx.createRadialGradient(ox, oy, 0, ox, oy, o.r)
      g.addColorStop(0, hexA(o.color, o.a))
      g.addColorStop(1, hexA(o.color, 0))
      ctx.beginPath()
      ctx.arc(ox, oy, o.r, 0, Math.PI * 2)
      ctx.fillStyle = g
      ctx.fill()
    }

    // 4. 粒子 + 连线
    for (let i = 0; i < particles.length; i++) {
      const p = particles[i]
      p.x += p.vx
      p.y += p.vy
      if (p.x < 0) p.x = W
      if (p.x > W) p.x = 0
      if (p.y < 0) p.y = H
      if (p.y > H) p.y = 0

      for (let j = i + 1; j < particles.length; j++) {
        const q = particles[j]
        const dx = p.x - q.x, dy = p.y - q.y
        const d = Math.sqrt(dx * dx + dy * dy)
        if (d < 85) {
          ctx.beginPath()
          ctx.moveTo(p.x, p.y)
          ctx.lineTo(q.x, q.y)
          ctx.strokeStyle = `rgba(148,180,240,${0.22 * (1 - d / 85)})`
          ctx.lineWidth = 0.6
          ctx.stroke()
        }
      }

      ctx.beginPath()
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2)
      ctx.fillStyle = hexA(p.color, p.alpha)
      ctx.fill()
    }

    // 5. 斜向光束
    const bx = (t * 0.4) % (W + 200) - 100
    const beam = ctx.createLinearGradient(bx, 0, bx + 80, H)
    beam.addColorStop(0,   'rgba(200,220,255,0)')
    beam.addColorStop(0.5, 'rgba(200,220,255,0.06)')
    beam.addColorStop(1,   'rgba(200,220,255,0)')
    ctx.save()
    ctx.transform(1, 0, -0.3, 1, 0, 0)
    ctx.fillStyle = beam
    ctx.fillRect(bx, 0, 80, H)
    ctx.restore()

    rafId = requestAnimationFrame(draw)
  }

  draw()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(rafId)
  window.removeEventListener('resize', () => {})
})
</script>

<style scoped>
/* ── 背景容器 ── */
.background-wrapper {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
  background: #f0f6ff;
}

/* ── 动画画布 ── */
.bg-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
}

/* ── 注册卡片 ── */
.register-card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 400px;
  padding: 40px;
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border-radius: 18px;
  border: 1px solid rgba(255, 255, 255, 0.9);
  box-shadow:
    0 8px 40px rgba(99, 130, 220, 0.12),
    0 2px 8px rgba(99, 130, 220, 0.07),
    inset 0 1px 0 #fff;
}

/* ── Logo 行 ── */
.logo-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 6px;
}

.logo-box {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  background: linear-gradient(135deg, #60a5fa, #818cf8);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.logo-box svg {
  width: 18px;
  height: 18px;
}

/* ── 标题 ── */
.title {
  font-size: 17px;
  font-weight: 600;
  color: #1e3a5f;
  margin: 0;
  letter-spacing: 0.02em;
}

.desc {
  text-align: center;
  color: #94a3b8;
  margin-bottom: 28px;
  font-size: 11px;
  letter-spacing: 0.08em;
}

/* ── 提示行 ── */
.tips {
  color: #94a3b8;
  text-align: right;
  font-size: 12px;
  margin-bottom: 16px;
}

.tips a {
  color: #3b82f6;
  text-decoration: none;
}

.tips a:hover {
  text-decoration: underline;
}

/* ── 注册按钮 ── */
.register-btn {
  height: 42px !important;
  font-size: 15px !important;
  border-radius: 9px !important;
  background: linear-gradient(135deg, #3b82f6 0%, #6366f1 100%) !important;
  border: none !important;
  letter-spacing: 0.06em;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.28) !important;
  transition: opacity 0.2s, box-shadow 0.2s !important;
}

.register-btn:hover {
  opacity: 0.92 !important;
  box-shadow: 0 6px 24px rgba(99, 102, 241, 0.38) !important;
}

/* ── 底部文字 ── */
.footer-text {
  font-size: 11px;
  color: #c0cce0;
  text-align: center;
  margin-top: 16px;
}

/* ── Ant Design 输入框适配 ── */
:deep(.ant-input),
:deep(.ant-input-affix-wrapper) {
  background: rgba(241, 245, 252, 0.8) !important;
  border-color: rgba(148, 180, 240, 0.35) !important;
  border-radius: 9px !important;
  color: #1e3a5f !important;
}

:deep(.ant-input:focus),
:deep(.ant-input-affix-wrapper:focus),
:deep(.ant-input-affix-wrapper-focused) {
  border-color: #3b82f6 !important;
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.12) !important;
}

:deep(.ant-input::placeholder),
:deep(.ant-input-affix-wrapper input::placeholder) {
  color: #b0bdd0 !important;
}

:deep(.ant-input-password .anticon) {
  color: #b0bdd0;
}

:deep(.ant-form-item-explain-error) {
  font-size: 12px;
  color: #f87171;
}

/* ── 移动端适配 ── */
@media screen and (max-width: 480px) {
  .register-card {
    margin: 20px;
    padding: 28px 20px;
  }
}
</style>
