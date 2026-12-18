<script setup>
import { h } from 'vue'
import { useTracking } from '~/composables/useTracking'

const { trackJoin } = useTracking()

const GithubIcon = () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: '15', height: '15', viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('path', { d: 'M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4' }),
  h('path', { d: 'M9 18c-4.51 2-5-2-7-2' })
])

const LinkedinIcon = () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: '15', height: '15', viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('path', { d: 'M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z' }),
  h('rect', { width: '4', height: '12', x: '2', y: '9' }),
  h('circle', { cx: '4', cy: '4', r: '2' })
])

const FacebookIcon = () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: '15', height: '15', viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('path', { d: 'M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z' })
])

const SlackIcon = () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', width: '15', height: '15', viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
  h('rect', { width: '3', height: '8', x: '13', y: '2', rx: '1.5' }),
  h('path', { d: 'M19 8.5V10h1.5A1.5 1.5 0 1 0 20 8.5Z' }),
  h('rect', { width: '8', height: '3', x: '14', y: '13', rx: '1.5' }),
  h('path', { d: 'M15.5 19H14v-1.5a1.5 1.5 0 1 0 1.5 1.5Z' }),
  h('rect', { width: '3', height: '8', x: '8', y: '14', rx: '1.5' }),
  h('path', { d: 'M5 15.5V14H3.5A1.5 1.5 0 1 0 5 15.5Z' }),
  h('rect', { width: '8', height: '3', x: '2', y: '8', rx: '1.5' }),
  h('path', { d: 'M8.5 5H10v1.5A1.5 1.5 0 1 0 8.5 5Z' })
])

const socials = [
  { icon: GithubIcon,   href: "https://github.com/CodeForPoznan", label: "GitHub" },
  { icon: LinkedinIcon, href: "https://www.linkedin.com/company/codeforpoznan/", label: "LinkedIn" },
  { icon: FacebookIcon, href: "https://www.facebook.com/CodeForPL", label: "Facebook" },
  { icon: SlackIcon,    href: "https://codeforpoznan.slack.com/", label: "Slack" },
]

const links = [
  { href: "#o-nas", label: "O nas" },
  { href: "#jak-dzialamy", label: "Jak działamy" },
  { href: "#spolecznosc", label: "Społeczność" },
  { href: "#nasze-projekty", label: "Projekty" },
]

const year = new Date().getFullYear()
</script>

<template>
     <!-- foreground const for dark and light modes -->
    <footer class="bg-footer rounded-tl-[40px]  rounded-tr-[40px]">
        <div class="max-w-7xl mx-auto px-6 py-16 grid grid-cols-1 md:grid-cols-3 gap-12">
            <div>
                <div class="flex items-center gap-2.5 mb-5">
                    <div class="w-7 h-7 bg-primary flex items-center justify-center">
                        <span class="font-display font-bold text-white text-[10px]">C4P</span>
                    </div>

                    <span class="font-display font-bold text-white text-sm">
                        Code for Poznan
                    </span>
                </div>

                <p class="font-body text-footer-muted text-sm leading-relaxed mb-6"
                >
                    Społeczność civic tech działająca na rzecz organizacji społecznych.
                    Część sieci Code for All.
                </p>

                <div class="flex gap-3">
                    <a
                        v-for="social in socials"
                        :key="social.label"
                        :href="social.href"
                        target="_blank"
                        rel="noopener noreferrer"
                        :aria-label="social.label"
                        :title="`Odwiedź profil na ${social.label}`"
                        @click="trackJoin(`footer_${social.label.toLowerCase()}`)"
                        class="w-8 h-8 border border-white/10 flex items-center justify-center text-footer-muted hover:text-primary hover:border-primary/40 transition-all"
                    >
                        <component :is="social.icon" />
                    </a>
                </div>
            </div>

            <div>
                <p class="font-mono text-footer-label text-xs uppercase tracking-[0.2em] mb-5">
                    Nawigacja
                </p>
                <ul class="flex flex-col gap-3">
                    <li v-for="l in links" :key="l">
                        <a 
                            :href="l.href"
                            class="font-body text-footer-muted hover:text-white text-sm transition-colors"
                        >
                            {{ l.label }}
                        </a>
                    </li>
                </ul>
            </div>

            <div id="kontakt" class="scroll-mt-24">
                <p class="font-mono text-footer-label text-xs uppercase tracking-[0.2em] mb-5">
                    Kontakt
                </p>
                <p class="font-body text-sm mb-1">
                    <a href="mailto:hello@codeforpoznan.pl" class="text-footer-muted hover:text-white underline underline-offset-4 decoration-white/30 hover:decoration-white transition-colors">hello@codeforpoznan.pl</a>
                </p>
                <p class="font-body text-footer-muted text-sm mb-8">Poznań, Polska</p>
                <a
                    href="#dolacz-do-nas"
                    @click="trackJoin('footer_join')"
                    class="font-display font-bold inline-block bg-primary rounded-md text-white px-6 py-2.5 text-sm hover:bg-primary-active transition-colors"
                >
                    Dołącz do nas
                </a>
            </div>
        </div>

        <div class="border-t border-[#ffffff]/8">
            <div class="max-w-7xl mx-auto px-6 py-5 flex flex-col md:flex-row items-center justify-between gap-3">
                <span class="font-mono text-footer-muted text-xs">© {{ year }} Code for Poznań · MIT License</span>
                <span class="font-mono text-footer-muted text-xs">Built with ❤ by volunteers</span>
            </div>
        </div>
    </footer>
</template>