<template>
    <div class="prose prose-sm max-w-none markdown-body prose-img:rounded-lg prose-img:border prose-img:border-gray-100 prose-img:shadow-sm"
        v-html="html"></div>
</template>
<script setup lang="ts">
import 'highlight.js/styles/atom-one-dark.css'

const props = defineProps<{
    content?: string
}>()

const { marked } = await import('marked')
const hljs = await import('highlight.js/lib/common').then(m => m.default ?? m)

const escapeHtml = (s: string) =>
    s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;')

marked.use({
    renderer: {
        code(code: string, infostring: string) {
            const lang = ((infostring || '').match(/\S*/) || [''])[0].toLowerCase()
            try {
                if (lang && hljs.getLanguage(lang)) {
                    const highlighted = hljs.highlight(code, { language: lang, ignoreIllegals: true }).value
                    return '<pre><code class="hljs language-' + lang + '">' + highlighted + '</code></pre>'
                }
                return '<pre><code class="hljs">' + escapeHtml(code) + '</code></pre>'
            } catch {
                return '<pre><code>' + escapeHtml(code) + '</code></pre>'
            }
        },
    },
})

const html = computed(() => {
    if (!props.content) return ''
    try {
        return marked.parse(props.content) as string
    } catch (e) {
        return ''
    }
})
</script>
