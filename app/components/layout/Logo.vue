<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

/*
 * Logo z dynamicznym kolorem znaków "<", "for", "_" i "/>".
 * Navbar jest przezroczysty, więc logo sprawdza kolor tła elementu,
 * który faktycznie znajduje się pod nim, i dobiera kontrastowy kolor:
 * ciemny na jasnym tle, jasny na ciemnym. Działa w obu trybach
 * i dla każdej sekcji bez dodatkowego oznaczania.
 */

const svgEl = ref<SVGSVGElement | null>(null)
const onDark = ref(false)

let frame = 0
let observer: MutationObserver | null = null

const parseRgba = (value: string): [number, number, number, number] | null => {
    const m = value.match(/rgba?\(([^)]+)\)/)
    if (!m) return null
    const parts = m[1].split(/[\s,\/]+/).filter(Boolean).map(Number)
    const [r, g, b] = parts
    const a = parts.length > 3 ? parts[3] : 1
    return [r, g, b, a]
}

const luminance = (r: number, g: number, b: number) => {
    const lin = (c: number) => {
        c /= 255
        return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4
    }
    return 0.2126 * lin(r) + 0.7152 * lin(g) + 0.0722 * lin(b)
}

// Kolor tła pierwszego nieprzezroczystego elementu pod danym punktem (z pominięciem navbara)
const backgroundAt = (x: number, y: number, ignore: Element | null) => {
    for (const el of document.elementsFromPoint(x, y)) {
        if (ignore && ignore.contains(el)) continue
        const rgba = parseRgba(getComputedStyle(el).backgroundColor)
        if (rgba && rgba[3] > 0.5) return rgba
    }
    return parseRgba(getComputedStyle(document.body).backgroundColor)
}

const update = () => {
    frame = 0
    const svg = svgEl.value
    if (!svg) return
    const rect = svg.getBoundingClientRect()
    if (!rect.width) return

    const nav = svg.closest('nav')
    const y = rect.top + rect.height / 2
    // Próbkujemy kilka punktów wzdłuż logo, żeby nie reagować na pojedynczy detal
    const samples = [0.1, 0.5, 0.9]
        .map(f => backgroundAt(rect.left + rect.width * f, y, nav))
        .filter((c): c is [number, number, number, number] => !!c)
    if (!samples.length) return

    const darkCount = samples.filter(([r, g, b]) => luminance(r, g, b) < 0.4).length
    onDark.value = darkCount > samples.length / 2
}

const schedule = () => {
    if (!frame) frame = requestAnimationFrame(update)
}

onMounted(() => {
    update()
    window.addEventListener('scroll', schedule, { passive: true })
    window.addEventListener('resize', schedule)
    // Zmiana trybu jasny/ciemny (klasa "dark" na <html>)
    observer = new MutationObserver(schedule)
    observer.observe(document.documentElement, { attributes: true, attributeFilter: ['class'] })
})

onBeforeUnmount(() => {
    window.removeEventListener('scroll', schedule)
    window.removeEventListener('resize', schedule)
    observer?.disconnect()
    if (frame) cancelAnimationFrame(frame)
})
</script>

<template>
    <svg
        ref="svgEl"
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 190 16"
        width="190"
        height="16"
        role="img"
        aria-label="Code for Poznań – strona główna"
        class="transition-colors duration-300"
        :class="onDark ? 'text-[#F8FAFC]' : 'text-[#231F20]'"
    >
            <path fill="currentColor" d="M7.6,5.9L2.3,7.8l5.3,1.9v2L0,8.8v-2l7.6-2.9V5.9z" />
            <path fill="#00ADEF" d="M12.1,12.8c-0.9-0.5-1.6-1.2-2.2-2c-0.5-0.9-0.8-1.9-0.8-3s0.3-2.1,0.8-3s1.2-1.6,2.2-2C13,2.3,14,2.1,15.2,2.1c1,0,1.8,0.2,2.6,0.5s1.4,0.8,2,1.5l-1.7,1.5c-0.8-0.9-1.7-1.3-2.8-1.3c-0.7,0-1.3,0.2-1.8,0.5s-1,0.7-1.3,1.3c-0.3,0.5-0.5,1.2-0.5,1.8s0.2,1.3,0.5,1.8s0.7,1,1.3,1.3c0.5,0.3,1.2,0.5,1.8,0.5c1.1,0,2-0.4,2.8-1.3l1.7,1.5c-0.5,0.6-1.2,1.1-2,1.5c-0.8,0.3-1.7,0.5-2.6,0.5C14,13.6,13,13.3,12.1,12.8z" />
            <path fill="#00ADEF" d="M23.5,12.8c-0.9-0.5-1.7-1.2-2.2-2.1s-0.8-1.9-0.8-2.9c0-1.1,0.3-2.1,0.8-2.9c0.5-0.9,1.2-1.6,2.2-2.1c0.9-0.5,2-0.7,3.1-0.7c1.2,0,2.2,0.2,3.1,0.7s1.6,1.2,2.2,2.1c0.5,0.9,0.8,1.9,0.8,2.9c0,1.1-0.3,2.1-0.8,2.9c-0.5,0.9-1.3,1.6-2.2,2.1c-0.9,0.5-2,0.7-3.1,0.7C25.5,13.6,24.4,13.3,23.5,12.8z M28.4,10.9c0.5-0.3,0.9-0.7,1.2-1.3c0.3-0.5,0.5-1.2,0.5-1.8S29.9,6.5,29.6,6s-0.7-1-1.2-1.3s-1.1-0.5-1.8-0.5c-0.7,0-1.2,0.2-1.8,0.5C24.3,5,23.9,5.4,23.6,6c-0.3,0.5-0.5,1.2-0.5,1.8s0.2,1.3,0.5,1.8s0.7,1,1.2,1.3s1.1,0.5,1.8,0.5C27.3,11.4,27.9,11.2,28.4,10.9z" />
            <path fill="#00ADEF" d="M34.6,2.3h5c1.2,0,2.3,0.2,3.2,0.7s1.6,1.1,2.2,1.9c0.5,0.8,0.8,1.8,0.8,2.9s-0.3,2.1-0.8,2.9c-0.5,0.8-1.2,1.5-2.2,1.9c-0.9,0.5-2,0.7-3.2,0.7h-5V2.3z M39.6,11.3c1.1,0,2-0.3,2.7-0.9c0.7-0.6,1-1.5,1-2.5c0-1.1-0.3-1.9-1-2.5s-1.5-0.9-2.7-0.9h-2.3v6.9h2.3V11.3z" />
            <path fill="#00ADEF" d="M56.4,11.3v2.1h-8.6V2.3h8.4v2.1h-5.8v2.4h5.2v2h-5.2v2.6L56.4,11.3L56.4,11.3z" />
            <path fill="currentColor" d="M59.2,14.2h7.9v1.4h-7.9C59.2,15.6,59.2,14.2,59.2,14.2z" />
            <path fill="currentColor" d="M71.8,5H74v1.9h-2.1v6.4h-2.5V6.9h-1.3V5h1.3V4.6c0-1,0.3-1.7,0.9-2.3s1.4-0.9,2.4-0.9c0.4,0,0.7,0,1.1,0.1c0.3,0.1,0.6,0.2,0.8,0.3l-0.7,1.8c-0.3-0.2-0.6-0.3-1-0.3c-0.8,0-1.1,0.4-1.1,1.2C71.8,4.5,71.8,5,71.8,5z" />
            <path fill="currentColor" d="M76.7,12.9C76,12.5,75.4,12,75,11.3S74.4,9.9,74.4,9s0.2-1.6,0.6-2.3s1-1.2,1.7-1.6s1.5-0.6,2.4-0.6s1.7,0.2,2.4,0.6c0.7,0.4,1.3,0.9,1.7,1.6c0.4,0.7,0.6,1.4,0.6,2.3s-0.2,1.6-0.6,2.3s-1,1.2-1.7,1.6s-1.5,0.6-2.4,0.6C78.3,13.5,77.5,13.3,76.7,12.9z M80.7,10.8c0.4-0.4,0.6-1,0.6-1.7s-0.2-1.3-0.6-1.7s-0.9-0.6-1.6-0.6c-0.6,0-1.2,0.2-1.6,0.6s-0.6,1-0.6,1.7s0.2,1.3,0.6,1.7s0.9,0.6,1.6,0.6C79.8,11.5,80.3,11.2,80.7,10.8z" />
            <path fill="currentColor" d="M89.1,5c0.5-0.2,1.1-0.3,1.7-0.3V7c-0.3,0-0.5,0-0.6,0c-0.7,0-1.3,0.2-1.7,0.6c-0.4,0.4-0.6,1-0.6,1.8v4h-2.5V4.8h2.4V6C88.2,5.5,88.6,5.2,89.1,5z" />
            <path fill="currentColor" d="M90.9,14.2h7.9v1.4h-7.9V14.2z" />
            <path fill="#00ADEF" d="M108,2.7c0.7,0.3,1.3,0.8,1.7,1.4c0.4,0.6,0.6,1.3,0.6,2.1s-0.2,1.5-0.6,2.1c-0.4,0.6-0.9,1.1-1.7,1.4c-0.7,0.3-1.6,0.5-2.6,0.5h-2.2v3.1h-2.6v-11h4.8C106.5,2.3,107.3,2.4,108,2.7z M107.1,7.7c0.4-0.3,0.6-0.8,0.6-1.4s-0.2-1.1-0.6-1.4s-1-0.5-1.8-0.5h-2.1v3.9h2.1C106.1,8.2,106.7,8,107.1,7.7z" />
            <path fill="#00ADEF" d="M114.6,12.8c-0.9-0.5-1.7-1.2-2.2-2.1s-0.8-1.9-0.8-2.9c0-1.1,0.3-2.1,0.8-2.9c0.5-0.9,1.2-1.6,2.2-2.1c0.9-0.5,2-0.7,3.1-0.7c1.2,0,2.2,0.2,3.1,0.7s1.6,1.2,2.2,2.1c0.5,0.9,0.8,1.9,0.8,2.9c0,1.1-0.3,2.1-0.8,2.9c-0.5,0.9-1.3,1.6-2.2,2.1c-0.9,0.5-2,0.7-3.1,0.7C116.5,13.6,115.5,13.3,114.6,12.8z M119.4,10.9c0.5-0.3,0.9-0.7,1.2-1.3c0.3-0.5,0.5-1.2,0.5-1.8S121,6.5,120.7,6s-0.7-1-1.2-1.3s-1.1-0.5-1.8-0.5c-0.7,0-1.2,0.2-1.8,0.5C115.4,5,115,5.4,114.7,6c-0.3,0.5-0.5,1.2-0.5,1.8s0.2,1.3,0.5,1.8s0.7,1,1.2,1.3s1.1,0.5,1.8,0.5C118.3,11.4,118.9,11.2,119.4,10.9z" />
            <path fill="#00ADEF" d="M134.6,11.3v2.1h-9.7v-1.7l6.1-7.3h-6V2.3h9.4V4l-6.1,7.3H134.6z" />
            <path fill="#00ADEF" d="M146.4,2.3v11.1h-2.1l-5.5-6.7v6.7h-2.5V2.3h2.1l5.5,6.7V2.3H146.4z" />
            <path fill="#00ADEF" d="M156.4,11h-5.2l-1,2.4h-2.6l5-11.1h2.5l5,11.1h-2.7L156.4,11z M155.6,9l-1.8-4.3L152,9H155.6z" />
            <path fill="#00ADEF" d="M171.4,2.3v11.1h-2.1l-5.5-6.7v6.7h-2.5V2.3h2.1l5.5,6.7V2.3H171.4z" />
            <path fill="currentColor" d="M178.4,0h2.2l-5.2,15h-2.2L178.4,0z" />
            <path fill="currentColor" d="M189.3,6.8v2.1l-7.6,2.9v-2l5.3-1.9L181.7,6V4L189.3,6.8z" />
    </svg>
</template>
