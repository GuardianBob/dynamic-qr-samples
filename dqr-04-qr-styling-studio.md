# QR Styling Studio: Reactive Rendering, Portable Configs & Multi-Format Export

> **Project:** Dynamic QR Updated — Vue 3 / Quasar frontend
> **Source:** `frontend/src/components/qr-generator/StyledQRCode.vue`,
> `frontend/src/pages/QRGenerator.vue`, `frontend/src/utils/qr-helpers.js`
> **Category:** Technical sophistication · Brand consistency · Designer UX

---

## 1. What it is

A full visual QR design studio built on top of the imperative `qr-code-styling`
library, wrapped in a **declarative, reactive Vue component**. It supports deep
visual customization (dot styles, corner styles, per-element colors, embedded
logo, error-correction level, text frame), exports to **PNG / JPG / SVG**, and
serializes the *entire* design to a portable JSON config that can be saved,
re-loaded, and shared as a brand template.

---

## 2. How it works

1. `StyledQRCode.vue` adapts the imperative `QRCodeStyling` instance to Vue's
   reactivity — props change → a deep watcher calls `.update()`.
2. The page captures the rendered DOM node with `dom-to-image` and offers the
   user PNG, JPG, or SVG output.
3. `createQRConfig()` snapshots every styling input into a structured object;
   `downloadConfig()` writes it to a JSON file, `loadConfig()` rehydrates it.
4. `localStorage` persistence quietly restores the user's last style on return.

---

## 3. Bridging an imperative library into reactive Vue

```javascript
// frontend/src/components/qr-generator/StyledQRCode.vue
import { defineComponent, ref, onMounted, watch } from 'vue'
import QRCodeStyling from 'qr-code-styling'

export default defineComponent({
  name: 'StyledQRCode',
  props: {
    data: { type: String, default: '' },
    width: { type: Number, default: 200 },
    // ... height, type, image, margin ...
    dotsOptions:          { type: Object, default: () => ({ color: '#000000', type: 'rounded' }) },
    cornersSquareOptions: { type: Object, default: () => ({ color: '#000000', type: 'extra-rounded' }) },
    cornersDotOptions:    { type: Object, default: () => ({ color: '#000000', type: 'dot' }) },
    backgroundOptions:    { type: Object, default: () => ({ color: 'transparent' }) },
    imageOptions:         { type: Object, default: () => ({ margin: 0, crossOrigin: 'anonymous' }) },
    qrOptions:            { type: Object, default: () => ({ errorCorrectionLevel: 'Q' }) }
  },
  setup(props) {
    const qrCodeContainer = ref(null)
    let qrCodeInstance = null

    const getQROptions = () => ({
      data: props.data, width: props.width, height: props.height, type: props.type,
      image: props.image === null ? undefined : props.image,
      margin: props.margin,
      dotsOptions: props.dotsOptions,
      cornersSquareOptions: props.cornersSquareOptions,
      cornersDotOptions: props.cornersDotOptions,
      backgroundOptions: props.backgroundOptions,
      imageOptions: props.imageOptions,
      qrOptions: props.qrOptions
    })

    onMounted(() => {
      qrCodeInstance = new QRCodeStyling(getQROptions())
      if (qrCodeContainer.value) qrCodeInstance.append(qrCodeContainer.value)
    })

    // Any prop change → re-render the existing instance (no teardown)
    watch(() => props, () => {
      if (qrCodeInstance) {
        qrCodeInstance.update({
          ...getQROptions(),
          image: props.image === null ? undefined : props.image
        })
      }
    }, { deep: true, immediate: false })

    return { qrCodeContainer }
  }
})
```

**Why this is the interesting part:**

- `qr-code-styling` is **imperative** (construct → `append` → `update`). This
  component cleanly adapts it to Vue's **declarative** model: parents just bind
  props, and the deep `watch` translates state into a single `.update()` call —
  no destroy/recreate churn.
- The `props.image === null ? undefined : props.image` guard is a deliberate
  normalization: the library treats `null` and `undefined` differently, and this
  prevents a "ghost logo" bug when the user clears the image.
- Sensible per-element defaults make the component usable with zero config while
  still fully overridable.

---

## 4. Multi-format export from a live DOM node

```javascript
// frontend/src/pages/QRGenerator.vue
import domtoimage from 'dom-to-image'

async function downloadQR(format) {
  const el = document.getElementById('element-to-export')
          || document.getElementById('element-to-export-mobile')   // responsive fallback
  if (!el) return

  try {
    let dataUrl
    const options = { width: width.value, height: height.value, quality: 1 }

    if (format === 'png')      dataUrl = await domtoimage.toPng(el, options)
    else if (format === 'jpg') dataUrl = await domtoimage.toJpeg(el, { ...options, bgcolor: 'white' })
    else if (format === 'svg') dataUrl = await domtoimage.toSvg(el, options)

    const link = document.createElement('a')
    link.download = `${qrName.value || 'qr-code'}.${format}`
    link.href = dataUrl
    link.click()
    $q.notify({ type: 'positive', message: `QR Code downloaded as ${format.toUpperCase()}` })
  } catch (error) {
    console.error('Error downloading QR code:', error)
    $q.notify({ type: 'negative', message: 'Failed to download QR code' })
  }
}
```

One function serves three formats. The **JPG branch injects `bgcolor: 'white'`**
because JPEG has no alpha channel — without it, a transparent background renders
black. Capturing the *whole export element* (not just the QR canvas) means the
text frame and styling come along in the output.

---

## 5. Portable design configs (save / share / restore)

```javascript
// frontend/src/utils/qr-helpers.js
export function createQRConfig(qrOptions, style, frameSettings = null) {
  return { props: qrOptions, style: style, frame: frameSettings }
}
```

```javascript
// frontend/src/pages/QRGenerator.vue  (download → JSON file)
function downloadConfig() {
  const config = createQRConfig(
    { data: destinationUrl.value, width: width.value, /* ...all style inputs... */
      image: logoImage.value, name: qrName.value },
    { borderRadius: `${borderRadius.value}px`, background: backgroundColor.value },
    showFrame.value ? { text: frameText.value, position: frameTextPosition.value, style: frameStyle.value } : null
  )
  const blob = new Blob([JSON.stringify(config, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `${qrName.value || 'qr-code'}-config.json`
  link.click()
  URL.revokeObjectURL(url)              // ← no memory leak: object URL released
}
```

```javascript
// rehydrate — defensive, default-filled
function loadConfig(config) {
  if (config.props) {
    destinationUrl.value = config.props.data || ''
    width.value = config.props.width || 200
    if (config.props.dotsOptions) {
      dotsColor.value = config.props.dotsOptions.color || '#000000'
      dotsType.value  = config.props.dotsOptions.type  || 'rounded'
    }
    // ... corners / image / qrOptions, each guarded + defaulted ...
  }
  if (config.frame) {
    showFrame.value = true
    frameStyle.value = { ...DEFAULT_FRAME_CONFIG.style, ...config.frame.style }  // merge, don't replace
  } else {
    showFrame.value = false
  }
}
```

The `{ props, style, frame }` envelope is a clean, versionable schema. `loadConfig`
is written **defensively** — every field has an `|| default`, and nested objects
are existence-checked — so a partial or older config never throws. Frame styling
is **merged** over defaults (`{ ...DEFAULT_FRAME_CONFIG.style, ...config.frame.style }`),
so new style keys added later still get sane values from old files.

---

## 6. Frictionless persistence

```javascript
// localStorage round-trip — last design restored on return
function saveToLocalStorage() {
  const config = createQRConfig(/* ...same snapshot... */)
  localStorage.setItem('dynamicQRConfig', JSON.stringify(config))
}

onMounted(() => {
  fetchNextId()
  const configString = localStorage.getItem('dynamicQRConfig')
  if (configString) {
    try {
      const config = JSON.parse(configString)
      if (config.style) {                       // restore *style only*, not stale data
        borderRadius.value = parseInt(config.style.borderRadius) || 24
        backgroundColor.value = config.style.background || '#ffffff'
      }
    } catch (e) { /* ignore corrupt cache */ }
  }
})
```

A thoughtful detail: on mount it restores **style only**, deliberately *not* the
old destination URL — branding persists, stale data doesn't.

---

## 7. Business impact

| Concern | How the studio addresses it |
|---|---|
| Brand consistency across many QR codes | Save one config → reuse as a template everywhere |
| Different output needs (print vs. web) | PNG / JPG / SVG from a single click |
| Re-doing styling every session | `localStorage` auto-restores the last look |
| Sharing a design with a teammate | Export JSON, hand it off, they `loadConfig` |

---

## 8. Technical highlights

- **Imperative→reactive adapter** — wraps `qr-code-styling` behind Vue props +
  deep watcher with in-place `.update()`.
- **Format-aware capture** — `dom-to-image` to PNG/JPG/SVG, with the JPEG
  alpha-channel fix.
- **Versionable config schema** (`{ props, style, frame }`) with defensive,
  default-filled, merge-based rehydration.
- **Resource hygiene** — `URL.revokeObjectURL` after every download.
- **UX polish** — style-only restore avoids resurrecting stale URLs.
