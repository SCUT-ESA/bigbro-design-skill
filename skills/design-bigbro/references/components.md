# Codex 风格组件样式与示例代码

所有组件均基于 [tokens.css](./tokens.css) 提供的 `--cw-*` 语义令牌编写，导入令牌后即可自动适配浅色与深色两套主题。

---

## 一、按钮家族

涵盖中性胶囊按钮、高对比确认按钮、主题强调按钮、危险按钮、透明图标按钮与悬浮玻璃工具组。

### 样式代码

```css
/* 胶囊操作按钮 */
.cw-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  height: 32px;
  padding: 0 14px;
  border: 0;
  border-radius: var(--cw-radius-pill);
  background: var(--cw-button-bg);
  color: var(--cw-text);
  font: inherit;
  font-size: 13px;
  font-weight: 500;
  white-space: nowrap;
  cursor: pointer;
  transition: background-color 120ms ease, color 120ms ease, opacity 120ms ease;
}
.cw-btn:hover:not(:disabled) {
  background: var(--cw-button-hover);
}
.cw-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* 高对比主操作按钮 */
.cw-btn-strong {
  background: var(--cw-strong);
  color: var(--cw-on-strong);
}
.cw-btn-strong:hover:not(:disabled) {
  background: var(--cw-strong);
  opacity: 0.86;
}

/* 主题强调按钮 */
.cw-btn-accent {
  background: var(--cw-accent);
  color: var(--cw-on-accent);
}
.cw-btn-accent:hover:not(:disabled) {
  background: var(--cw-accent-hover);
}

/* 危险操作按钮，淡底配深红字 */
.cw-btn-danger {
  background: var(--cw-danger-soft);
  color: var(--cw-danger);
}
.cw-btn-danger:hover:not(:disabled) {
  background: color-mix(in srgb, var(--cw-danger) 18%, transparent);
}

/* 透明底方形图标按钮 */
.cw-icon-btn {
  display: inline-grid;
  place-items: center;
  flex: none;
  width: 28px;
  height: 28px;
  padding: 0;
  border: 0;
  border-radius: var(--cw-radius-md);
  background: transparent;
  color: var(--cw-text-muted);
  cursor: pointer;
  transition: background-color 120ms ease, color 120ms ease;
}
.cw-icon-btn:hover:not(:disabled) {
  background: var(--cw-hover);
  color: var(--cw-text);
}
.cw-icon-btn:is(:active:not(:disabled), .is-active, [aria-pressed='true']) {
  background: var(--cw-active);
  color: var(--cw-text);
}
.cw-icon-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* 悬浮玻璃工具组与图文工具按钮 */
.cw-toolbar-group {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  height: 40px;
  padding: 4px;
  box-sizing: border-box;
  border: 1px solid color-mix(in srgb, var(--cw-border) 80%, transparent);
  border-radius: var(--cw-radius-lg);
  background: color-mix(in srgb, var(--cw-surface) 84%, transparent);
  -webkit-backdrop-filter: blur(16px) saturate(1.6);
  backdrop-filter: blur(16px) saturate(1.6);
  box-shadow: 0 1px 2px rgb(0 0 0 / 0.06), 0 6px 18px rgb(0 0 0 / 0.1);
}
.cw-toolbar-sep {
  width: 1px;
  height: 16px;
  margin: 0 4px;
  background: var(--cw-border);
}
.cw-tool-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 30px;
  padding: 0 10px 0 8px;
  border: 0;
  border-radius: var(--cw-radius-md);
  background: transparent;
  color: var(--cw-text-muted);
  font: inherit;
  font-size: 13px;
  font-weight: 500;
  white-space: nowrap;
  cursor: pointer;
  transition: background-color 120ms ease, color 120ms ease;
}
.cw-tool-btn:hover:not(:disabled) {
  background: var(--cw-control-bg);
  color: var(--cw-text);
}
.cw-tool-btn.is-active {
  background: var(--cw-accent-soft);
  color: var(--cw-accent);
}
```

### 结构示例

```html
<div style="display: flex; align-items: center; gap: 8px;">
  <button type="button" class="cw-btn">取消</button>
  <button type="button" class="cw-btn cw-btn-strong">保存设置</button>
  <button type="button" class="cw-btn cw-btn-accent">立即运行</button>
  <button type="button" class="cw-btn cw-btn-danger">清除记录</button>
</div>

<div class="cw-toolbar-group" role="toolbar" aria-label="画布工具">
  <button type="button" class="cw-tool-btn is-active">移动</button>
  <button type="button" class="cw-tool-btn">旋转</button>
  <span class="cw-toolbar-sep" aria-hidden="true"></span>
  <button type="button" class="cw-tool-btn">复位</button>
</div>
```

---

## 二、自定义下拉框

采用圆角中性触发器与 `14px` 圆角浮层，选中项以右侧对勾标示，替代浏览器原生下拉弹层。

### 样式代码

```css
/* 下拉触发器 */
.cw-select {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  box-sizing: border-box;
  min-width: 0;
  max-width: 100%;
  height: 32px;
  padding: 0 10px 0 12px;
  border: 1px solid var(--cw-control-border);
  border-radius: 10px;
  background: var(--cw-control-bg);
  color: var(--cw-control-text);
  font: inherit;
  font-size: 13px;
  font-weight: 450;
  line-height: 1;
  text-align: left;
  cursor: pointer;
  transition: background-color 120ms ease, border-color 120ms ease;
}
.cw-select-sm {
  height: 26px;
  padding: 0 8px 0 10px;
  border-radius: var(--cw-radius-md);
  font-size: 12px;
}
.cw-select-block {
  display: flex;
  width: 100%;
}
.cw-select:hover:not(:disabled),
.cw-select[aria-expanded='true'] {
  background: var(--cw-control-hover);
}
.cw-select:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.cw-select-value {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.cw-select-value.is-placeholder {
  color: var(--cw-control-muted);
}
.cw-select-chevron {
  flex: none;
  color: var(--cw-control-muted);
  transition: transform 160ms ease;
}
.cw-select[aria-expanded='true'] .cw-select-chevron {
  transform: rotate(180deg);
}

/* 下拉菜单浮层 */
.cw-select-menu {
  position: fixed;
  z-index: 10060;
  display: flex;
  flex-direction: column;
  gap: 1px;
  box-sizing: border-box;
  padding: 5px;
  overflow: hidden auto;
  border: 1px solid var(--cw-menu-border);
  border-radius: 14px;
  background: var(--cw-menu-bg);
  color: var(--cw-control-text);
  box-shadow: var(--cw-menu-shadow);
  font-size: 13px;
  scrollbar-width: thin;
  transform-origin: top center;
  animation: cw-select-in 140ms cubic-bezier(0.16, 1, 0.3, 1);
}
.cw-select-menu[data-placement='top'] {
  transform-origin: bottom center;
}

/* 可选菜单内搜索栏 */
.cw-select-search {
  flex: none;
  box-sizing: border-box;
  width: 100%;
  height: 32px;
  margin-bottom: 4px;
  padding: 0 10px;
  border: 0;
  border-radius: 9px;
  outline: none;
  background: var(--cw-item-hover);
  color: var(--cw-control-text);
  font: inherit;
  font-size: 13px;
}
.cw-select-search::placeholder {
  color: var(--cw-control-muted);
}

/* 菜单选项行 */
.cw-select-option {
  display: flex;
  align-items: center;
  gap: 12px;
  min-height: 34px;
  box-sizing: border-box;
  padding: 6px 10px 6px 12px;
  border-radius: 9px;
  color: var(--cw-control-text);
  cursor: pointer;
  user-select: none;
}
.cw-select-option.is-active {
  background: var(--cw-item-hover);
}
.cw-select-option[aria-disabled='true'] {
  opacity: 0.4;
  cursor: not-allowed;
}
.cw-select-option-text {
  display: grid;
  flex: 1;
  min-width: 0;
  gap: 2px;
}
.cw-select-option-text > * {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.cw-select-option-text small {
  color: var(--cw-control-muted);
  font-size: 11px;
}
.cw-select-check {
  flex: none;
  color: var(--cw-control-text);
}

@keyframes cw-select-in {
  from {
    opacity: 0;
    transform: translateY(-3px) scale(0.98);
  }
}
@media (prefers-reduced-motion: reduce) {
  .cw-select-menu {
    animation: none;
  }
}
```

### React 交互示例

```tsx
import { useEffect, useId, useLayoutEffect, useRef, useState, type KeyboardEvent } from 'react'
import { createPortal } from 'react-dom'

export interface SelectOption<T extends string | number = string> {
  value: T
  label: string
  sublabel?: string
  disabled?: boolean
}

export interface SelectProps<T extends string | number = string> {
  value: T
  options: SelectOption<T>[]
  onChange: (value: T) => void
  placeholder?: string
  disabled?: boolean
  size?: 'default' | 'sm'
  block?: boolean
}

const GAP = 6
const EDGE = 8

export function Select<T extends string | number = string>({
  value,
  options,
  onChange,
  placeholder = '请选择',
  disabled = false,
  size = 'default',
  block = false,
}: SelectProps<T>) {
  const listId = `select-${useId().replace(/:/g, '')}`
  const [open, setOpen] = useState(false)
  const [active, setActive] = useState(-1)
  const triggerRef = useRef<HTMLButtonElement>(null)
  const menuRef = useRef<HTMLDivElement>(null)
  const selectedIndex = options.findIndex(item => item.value === value)
  const selected = options[selectedIndex]

  const step = (from: number, dir: 1 | -1) => {
    for (let i = 1; i <= options.length; i++) {
      const next = (from + dir * i + options.length * 2) % options.length
      if (!options[next]?.disabled) return next
    }
    return from
  }

  const close = (restoreFocus = false) => {
    setOpen(false)
    if (restoreFocus) triggerRef.current?.focus()
  }

  const choose = (index: number) => {
    const item = options[index]
    if (!item || item.disabled) return
    if (item.value !== value) onChange(item.value)
    close(true)
  }

  // 根据视口剩余空间自动决定向下或向上展开
  const place = () => {
    const anchor = triggerRef.current
    const panel = menuRef.current
    if (!anchor || !panel) return
    const rect = anchor.getBoundingClientRect()
    panel.style.minWidth = `${Math.max(rect.width, 168)}px`
    const below = innerHeight - rect.bottom - GAP - EDGE
    const above = rect.top - GAP - EDGE
    const upward = below < Math.min(panel.scrollHeight, 320) && above > below
    panel.style.maxHeight = `${Math.max(96, Math.min(320, upward ? above : below))}px`
    const left = Math.min(rect.left, innerWidth - panel.offsetWidth - EDGE)
    panel.style.left = `${Math.max(EDGE, left)}px`
    panel.style.top = upward ? 'auto' : `${rect.bottom + GAP}px`
    panel.style.bottom = upward ? `${innerHeight - rect.top + GAP}px` : 'auto'
    panel.dataset.placement = upward ? 'top' : 'bottom'
  }

  useLayoutEffect(() => {
    if (open) place()
  }, [open, options])

  useEffect(() => {
    if (!open) return
    const onPointerDown = (event: PointerEvent) => {
      const target = event.target as Node
      if (!triggerRef.current?.contains(target) && !menuRef.current?.contains(target)) {
        setOpen(false)
      }
    }
    document.addEventListener('pointerdown', onPointerDown)
    addEventListener('resize', place)
    addEventListener('scroll', place, true)
    return () => {
      document.removeEventListener('pointerdown', onPointerDown)
      removeEventListener('resize', place)
      removeEventListener('scroll', place, true)
    }
  }, [open])

  const onKeyDown = (event: KeyboardEvent) => {
    if (disabled) return
    if (!open) {
      if (['ArrowDown', 'ArrowUp', 'Enter', ' '].includes(event.key)) {
        event.preventDefault()
        setActive(selectedIndex >= 0 ? selectedIndex : step(-1, 1))
        setOpen(true)
      }
      return
    }
    if (event.key === 'Escape') {
      event.preventDefault()
      close(true)
    } else if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
      event.preventDefault()
      setActive(prev => step(prev, event.key === 'ArrowDown' ? 1 : -1))
    } else if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault()
      choose(active)
    }
  }

  return (
    <>
      <button
        ref={triggerRef}
        type="button"
        role="combobox"
        disabled={disabled}
        aria-haspopup="listbox"
        aria-expanded={open}
        aria-controls={open ? listId : undefined}
        className={`cw-select${size === 'sm' ? ' cw-select-sm' : ''}${block ? ' cw-select-block' : ''}`}
        onClick={() => {
          if (open) close()
          else {
            setActive(selectedIndex >= 0 ? selectedIndex : step(-1, 1))
            setOpen(true)
          }
        }}
        onKeyDown={onKeyDown}
      >
        <span className={`cw-select-value${selected ? '' : ' is-placeholder'}`}>
          {selected?.label ?? placeholder}
        </span>
        <svg className="cw-select-chevron" width="12" height="12" viewBox="0 0 12 12" fill="none" aria-hidden="true">
          <path d="m3 4.5 3 3 3-3" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round" />
        </svg>
      </button>

      {open &&
        createPortal(
          <div
            ref={menuRef}
            id={listId}
            role="listbox"
            className="cw-select-menu"
            onMouseDown={event => event.preventDefault()}
          >
            {options.map((item, index) => {
              const isSelected = index === selectedIndex
              return (
                <div
                  key={String(item.value)}
                  role="option"
                  aria-selected={isSelected}
                  aria-disabled={item.disabled || undefined}
                  className={`cw-select-option${index === active ? ' is-active' : ''}`}
                  onPointerMove={() => !item.disabled && setActive(index)}
                  onClick={() => choose(index)}
                >
                  <span className="cw-select-option-text">
                    <span>{item.label}</span>
                    {item.sublabel && <small>{item.sublabel}</small>}
                  </span>
                  {isSelected && (
                    <svg className="cw-select-check" width="14" height="14" viewBox="0 0 14 14" fill="none" aria-hidden="true">
                      <path d="m3 7.2 2.6 2.6L11 4.4" stroke="currentColor" strokeWidth="1.4" strokeLinecap="round" strokeLinejoin="round" />
                    </svg>
                  )}
                </div>
              )
            })}
          </div>,
          document.body
        )}
    </>
  )
}
```

---

## 三、多选栏与分段切换栏

包含可多选的胶囊标签栏，以及单选分段切换栏，视觉上以浅灰基底配高对比选中态区分层次。

### 样式代码

```css
/* 胶囊多选栏 */
.cw-chip-group {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.cw-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 28px;
  padding: 0 12px;
  border: 0;
  border-radius: var(--cw-radius-pill);
  background: var(--cw-control-bg);
  color: var(--cw-text-muted);
  font: inherit;
  font-size: 12px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 120ms ease, color 120ms ease;
}
.cw-chip:hover:not(:disabled) {
  background: var(--cw-control-hover);
  color: var(--cw-text);
}
.cw-chip[aria-pressed='true'],
.cw-chip.is-active {
  background: var(--cw-strong);
  color: var(--cw-on-strong);
}

/* 分段切换栏 */
.cw-segmented {
  display: inline-flex;
  gap: 2px;
  padding: 3px;
  border-radius: 10px;
  background: var(--cw-control-bg);
}
.cw-segmented-item {
  height: 28px;
  padding: 0 14px;
  border: 0;
  border-radius: var(--cw-radius-md);
  background: transparent;
  color: var(--cw-text-muted);
  font: inherit;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 120ms ease, color 120ms ease, box-shadow 120ms ease;
}
.cw-segmented-item:hover {
  color: var(--cw-text);
}
.cw-segmented-item[aria-pressed='true'] {
  background: var(--cw-surface);
  color: var(--cw-text);
  box-shadow: 0 1px 3px #0000001f;
}

/* 左侧分组导航列表 */
.cw-nav-list {
  display: grid;
  gap: 2px;
}
.cw-nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  height: 34px;
  padding: 0 10px;
  border: 0;
  border-radius: var(--cw-radius-md);
  background: transparent;
  color: var(--cw-text-muted);
  font: inherit;
  font-size: 13.5px;
  text-align: left;
  cursor: pointer;
  transition: background-color 120ms ease, color 120ms ease;
}
.cw-nav-item:hover {
  background: var(--cw-hover);
  color: var(--cw-text);
}
.cw-nav-item[aria-current='page'],
.cw-nav-item[aria-pressed='true'] {
  background: var(--cw-active);
  color: var(--cw-text);
  font-weight: 600;
}
```

### React 多选栏示例

```tsx
import { useState } from 'react'

const FILTERS = ['全部', '界面令牌', '下拉框', '按钮', '浮层']

export function MultiSelectBar() {
  const [selected, setSelected] = useState<string[]>(['下拉框', '按钮'])

  const toggle = (item: string) => {
    setSelected(prev =>
      prev.includes(item) ? prev.filter(tag => tag !== item) : [...prev, item]
    )
  }

  return (
    <div className="cw-chip-group" role="group" aria-label="组件筛选">
      {FILTERS.map(item => {
        const active = selected.includes(item)
        return (
          <button
            key={item}
            type="button"
            className="cw-chip"
            aria-pressed={active}
            onClick={() => toggle(item)}
          >
            {item}
          </button>
        )
      })}
    </div>
  )
}
```

### 分段切换栏示例

```html
<div class="cw-segmented" role="group" aria-label="视图模式">
  <button type="button" class="cw-segmented-item" aria-pressed="true">常规</button>
  <button type="button" class="cw-segmented-item" aria-pressed="false">高级</button>
  <button type="button" class="cw-segmented-item" aria-pressed="false">只读</button>
</div>
```

---

## 四、输入框、搜索框与中性滑块

输入框聚焦采用柔和边界变化，摒弃刺眼外发光；滑块默认使用圆形中性拇指，配合胶囊数值标签呈现读数。

### 样式代码

```css
/* 常规输入框 */
.cw-input {
  box-sizing: border-box;
  width: 100%;
  height: 36px;
  padding: 0 12px;
  border: 1px solid var(--cw-card-border);
  border-radius: 10px;
  outline: none;
  background: var(--cw-field);
  color: var(--cw-text);
  font: inherit;
  font-size: 13px;
  transition: border-color 120ms ease, box-shadow 120ms ease;
}
.cw-input::placeholder {
  color: var(--cw-text-muted);
  opacity: 0.75;
}
.cw-input:hover {
  border-color: var(--cw-border-strong);
}
.cw-input:focus {
  border-color: var(--cw-accent);
  box-shadow: 0 0 0 3px var(--cw-hover);
}

/* 带图标搜索框 */
.cw-search-box {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 34px;
  padding: 0 10px;
  border: 1px solid var(--cw-border);
  border-radius: 10px;
  background: var(--cw-field);
  color: var(--cw-text-subtle);
  transition: border-color 120ms ease, box-shadow 120ms ease;
}
.cw-search-box:focus-within {
  border-color: var(--cw-border-strong);
  box-shadow: 0 0 0 3px var(--cw-hover);
}
.cw-search-box input {
  flex: 1;
  min-width: 0;
  border: 0;
  background: transparent;
  color: var(--cw-text);
  font: inherit;
  font-size: 13px;
}
.cw-search-box input:focus {
  outline: none;
}

/* Codex 中性滑块与数值胶囊 */
.cw-range {
  --range-fill-color: var(--cw-strong);
  --range-track: color-mix(in srgb, var(--cw-control-muted) 28%, var(--cw-menu-bg));
  --range-bg: linear-gradient(
    to right,
    var(--range-fill-color) 0%,
    var(--range-fill-color) var(--range-progress, 50%),
    var(--range-track) var(--range-progress, 50%),
    var(--range-track) 100%
  );
  appearance: none;
  -webkit-appearance: none;
  display: block;
  width: 100%;
  height: 28px;
  margin: 0;
  background: transparent;
  cursor: pointer;
}
.cw-range::-webkit-slider-runnable-track {
  height: 3px;
  border-radius: 2px;
  background: var(--range-bg);
}
.cw-range::-webkit-slider-thumb {
  appearance: none;
  -webkit-appearance: none;
  width: 13px;
  height: 13px;
  margin-top: -5px;
  border: 0;
  border-radius: 50%;
  background: var(--cw-menu-bg);
  box-shadow: 0 0 0 1px var(--cw-control-muted);
}
.cw-range:is(:hover, :active)::-webkit-slider-thumb {
  box-shadow: 0 0 0 1px var(--cw-strong), 0 0 0 4px var(--cw-active);
}
.cw-range-value {
  padding: 2px 7px;
  border-radius: var(--cw-radius-pill);
  background: var(--cw-control-bg);
  color: var(--cw-control-muted);
  font-size: 12px;
  font-weight: 550;
  font-variant-numeric: tabular-nums;
}
```

### 结构示例

```html
<input type="text" class="cw-input" placeholder="输入接口地址" />

<label class="cw-search-box">
  <svg width="14" height="14" viewBox="0 0 16 16" fill="none" aria-hidden="true">
    <circle cx="7" cy="7" r="4.5" stroke="currentColor" stroke-width="1.4" />
    <path d="m10.5 10.5 3 3" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" />
  </svg>
  <input type="search" placeholder="搜索组件或配置项" />
</label>

<div style="display: flex; align-items: center; gap: 10px;">
  <input type="range" class="cw-range" min="0" max="100" value="60" style="--range-progress: 60%;" />
  <span class="cw-range-value">60%</span>
</div>
```

---

## 五、浮层面板、状态提示与气泡

### 样式代码

```css
/* 轻量卡片与浮层面板 */
.cw-card {
  border: 1px solid var(--cw-card-border);
  border-radius: var(--cw-radius-lg);
  background: var(--cw-surface);
}
.cw-popover {
  box-sizing: border-box;
  min-width: 200px;
  padding: 12px;
  border: 1px solid var(--cw-menu-border);
  border-radius: 14px;
  background: var(--cw-menu-bg);
  color: var(--cw-control-text);
  box-shadow: var(--cw-menu-shadow);
  transform-origin: top center;
  animation: cw-popover-in 140ms cubic-bezier(0.16, 1, 0.3, 1);
}

/* 右下角轻提示 */
.cw-toast {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 10010;
  display: flex;
  align-items: center;
  gap: 10px;
  max-width: min(360px, calc(100vw - 40px));
  padding: 10px 14px;
  border: 1px solid var(--cw-menu-border);
  border-radius: var(--cw-radius-lg);
  background: var(--cw-menu-bg);
  color: var(--cw-control-text);
  box-shadow: var(--cw-menu-shadow);
  font-size: 13px;
  line-height: 1.5;
}
.cw-status-dot {
  flex: none;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--cw-success);
}

/* 胶囊工具提示 */
.cw-tooltip {
  display: inline-block;
  padding: 6px 12px;
  border-radius: var(--cw-radius-pill);
  background: var(--cw-tooltip-bg);
  color: var(--cw-tooltip-text);
  box-shadow: var(--cw-tooltip-shadow);
  font-size: 12px;
  font-weight: 500;
  line-height: 1.4;
}

@keyframes cw-popover-in {
  from {
    opacity: 0;
    transform: translateY(-3px) scale(0.98);
  }
}
@media (prefers-reduced-motion: reduce) {
  .cw-popover {
    animation: none;
  }
}
```

### 结构示例

```html
<div class="cw-toast" role="status" aria-live="polite">
  <span class="cw-status-dot" aria-hidden="true"></span>
  <span>配置已保存并自动应用到深浅双主题</span>
</div>
```

---

## 六、主题切换最小示例

在 `html` 根元素上切换 `data-theme` 属性即可驱动整套组件同步换肤，默认值为 `light`。

```ts
export type AppearanceTheme = 'light' | 'dark'

const THEME_STORAGE_KEY = 'app:appearance-theme'

export function resolveTheme(value: unknown): AppearanceTheme {
  return value === 'dark' ? 'dark' : 'light'
}

export function applyTheme(theme: AppearanceTheme): void {
  document.documentElement.dataset.theme = theme
  localStorage.setItem(THEME_STORAGE_KEY, theme)
}
```
