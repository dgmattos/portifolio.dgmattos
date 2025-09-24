<template>
  <q-page class="bg-page q-pb-xl">
    <!-- HERO -->
    <section class="container q-pt-xl q-pb-lg">
      <div class="row items-center q-col-gutter-xl">
        <div class="col-12 col-md-auto flex justify-center">
          <q-avatar size="180px" class="shadow-3">
            <q-img src="/assets/profile-2021.c392d59e.jpeg" alt="Deivid Gustavo Mattos" ratio="1" />
          </q-avatar>
        </div>
        <div class="col-12 col-md">
          <div class="text-h3 text-weight-bold">Deivid Gustavo Mattos</div>
          <div class="text-subtitle1 text-grey-6 q-mt-xs">Full‑stack Developer • Analista Judiciário</div>

          <div class="row q-col-gutter-sm q-mt-md">
            <div class="col-auto">
              <q-btn round color="primary" icon="mdi-printer" @click="printPage" :aria-label="'Imprimir'"/>
            </div>
            <div class="col-auto" v-for="link in social" :key="link.icon">
              <q-btn :href="link.href" target="_blank" round color="primary" :icon="link.icon" :title="link.title"/>
            </div>
            <div class="col-auto">
              <q-btn round :icon="dark.isActive ? 'brightness_7' : 'brightness_4'" color="grey-9" flat @click="toggleDark" />
            </div>
          </div>

          <div class="q-mt-md">
            <q-chip color="primary" text-color="white" icon="mdi-map-marker-outline">Serra • ES • Brasil</q-chip>
            <q-chip color="secondary" text-color="white" icon="mdi-calendar-star">Desde 2012 em tecnologia</q-chip>
          </div>
        </div>
      </div>
    </section>

    <!-- SOBRE -->
    <section class="container">
      <div class="text-h5 text-weight-medium q-mb-sm">Sobre</div>
      <q-card flat bordered class="q-pa-md bg-card">
        <div class="text-body1 text-justify">
          Comecei em tecnologia por curiosidade, lá em 2007, brincando no “inspecionar elemento". Em 2012 virei DEV
          em Vitória/ES e, desde então, atuo no desenvolvimento web de ponta a ponta: do front com Vue.js + Quasar ao back com C#, PHP e Python,
          integrando bancos SQL (SQL Server, MySQL, Oracle) e automatizando rotinas de negócio. Hoje equilibro código limpo, UX objetiva e
          entrega rápida.
        </div>
      </q-card>
    </section>

    <!-- CARGO ATUAL -->
    <section class="container q-mt-xl">
      <div class="text-h5 text-weight-medium q-mb-sm">Cargo atual</div>
      <q-card flat bordered class="q-pa-md bg-card">
        <div class="row items-center q-col-gutter-md">
          <div class="col-auto">
            <q-icon name="mdi-scale-balance" size="40px" class="text-primary" />
          </div>
          <div class="col">
            <div class="text-subtitle1 text-weight-bold">Analista Judiciário Full‑stack — Tribunal de Justiça do Espírito Santo (TJES)</div>
            <div class="text-body2">Desde <b>10/12/2024</b> • Desenvolvimento full‑stack, integrações, automações e UX para sistemas judiciais.</div>
          </div>
        </div>
      </q-card>
    </section>

    <!-- SKILLS -->
    <section class="container q-mt-xl">
      <div class="text-h5 text-weight-medium">Stack favorita</div>
      <div class="q-mt-sm">
        <q-chip v-for="s in favStack" :key="s" color="primary" text-color="white" icon="mdi-star-circle" class="q-mr-sm q-mb-sm">{{ s }}</q-chip>
      </div>

      <div class="text-h6 q-mt-lg">Outras habilidades</div>
      <div class="q-mt-sm">
        <q-chip v-for="s in otherSkills" :key="s" color="grey-8" text-color="white" class="q-mr-sm q-mb-sm">{{ s }}</q-chip>
      </div>
    </section>

    <!-- EXPERIÊNCIA PROFISSIONAL -->
    <section class="container q-mt-xl">
      <div class="text-h5 text-weight-medium q-mb-md">Experiência Profissional</div>

      <q-timeline color="primary" layout="comfortable">
        <q-timeline-entry
          title="Tribunal de Justiça do ES"
          subtitle="Analista Judiciário Full‑stack"
          side="left"
          :body="tjesBody"
          icon="mdi-scale-balance"
          :subtitle-class="'text-primary'"
        >
          <template #subtitle>10/12/2024 – atual</template>
        </q-timeline-entry>

        <q-timeline-entry
          title="Maveric Tecnologia"
          subtitle="Desenvolvedor Full‑stack"
          side="left"
          icon="mdi-briefcase"
        >
          <div class="text-body2">
            Projetos web com Vue.js/Quasar, APIs em C#/PHP, automações e consultoria. Foco em eficiência e redução de custos.
          </div>
          <div class="text-caption text-grey-6 q-mt-xs">01/2020 – presente</div>
        </q-timeline-entry>

        <q-timeline-entry
          title="Sollo"
          subtitle="Desenvolvedor Full‑stack"
          side="left"
          icon="mdi-hand-heart"
        >
          <div class="text-body2">
            Plataforma de doações online e clube de assinaturas com integrações de pagamento e antifraude. Front em Vue/Quasar, back em C#.
          </div>
          <div class="text-caption text-grey-6 q-mt-xs">03/2020 – 02/2024</div>
        </q-timeline-entry>

        <q-timeline-entry
          title="Betha Espaço Imóveis"
          subtitle="Desenvolvedor Full‑stack"
          side="left"
          icon="mdi-home-city"
        >
          <div class="text-body2">
            Integrações com sistemas legados, API gateway, microserviços e dashboards. C#, Vue.js/Quasar, automação de rotinas.
          </div>
          <div class="text-caption text-grey-6 q-mt-xs">11/2013 – presente</div>
        </q-timeline-entry>

        <q-timeline-entry
          title="Teknow Tecnologia"
          subtitle="Desenvolvedor Web"
          side="left"
          icon="mdi-laptop"
        >
          <div class="text-body2">
            Sites institucionais, e‑commerce e apps iOS. HTML/CSS/JS, jQuery e PHP.
          </div>
          <div class="text-caption text-grey-6 q-mt-xs">05/2011 – 10/2013</div>
        </q-timeline-entry>
      </q-timeline>
    </section>

    <!-- PROJETOS (layout simplificado) -->
    <section class="container q-mt-xl">
      <div class="row items-center q-col-gutter-sm q-mb-sm">
        <div class="col">
          <div class="text-h5 text-weight-medium">Projetos</div>
          <div class="text-caption text-grey-6">Lista objetiva, com miniaturas e tags.</div>
        </div>
        <div class="col-auto">
          <q-input v-model="search" dense outlined placeholder="Buscar…" clearable :debounce="150" style="min-width: 220px">
            <template #prepend><q-icon name="search"/></template>
          </q-input>
        </div>
      </div>

      <q-card flat bordered class="bg-card">
        <q-list separator>
          <q-item v-for="p in filteredProjects" :key="p.title" clickable>
            <q-item-section avatar>
              <q-avatar square size="64px">
                <q-img :src="p.img" :alt="p.title" ratio="1"/>
              </q-avatar>
            </q-item-section>

            <q-item-section>
              <q-item-label class="text-subtitle1 text-weight-medium">{{ p.title }}</q-item-label>
              <q-item-label caption class="text-grey-6 q-mt-xs">{{ p.desc }}</q-item-label>
              <div class="q-mt-sm">
                <q-chip v-for="t in p.tags" :key="t" dense color="grey-8" text-color="white" class="q-mr-xs q-mb-xs">{{ t }}</q-chip>
              </div>
            </q-item-section>

            <q-item-section side v-if="p.link">
              <q-btn :href="p.link" target="_blank" size="sm" outline color="primary" icon="open_in_new" label="ver"/>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card>
    </section>

    <!-- FORMAÇÃO -->
    <section class="container q-mt-xl">
      <div class="text-h5 text-weight-medium q-mb-sm">Formação</div>
      <div class="row q-col-gutter-md">
        <div v-for="f in formacao" :key="f" class="col-12 col-sm-6 col-md-4">
          <q-card flat bordered class="q-pa-md bg-card">
            <q-icon name="mdi-medal" class="text-amber-7 q-mr-sm" />
            <span class="text-body2">{{ f }}</span>
          </q-card>
        </div>
      </div>
    </section>

    <!-- CONTATO -->
    <section class="container q-mt-xl">
      <div class="text-h5 text-weight-medium q-mb-sm">Contato</div>
      <div class="row q-col-gutter-sm">
        <div class="col-auto" v-for="c in contatos" :key="c.icon">
          <q-btn :href="c.href" target="_blank" outline rounded :icon="c.icon">{{ c.label }}</q-btn>
        </div>
      </div>
    </section>

    <footer class="q-mt-xl q-pt-lg q-pb-xl bg-primary text-white">
      <div class="container text-center">
        <div class="text-body1">© {{ new Date().getFullYear() }} Deivid Gustavo Mattos</div>
      </div>
    </footer>
  </q-page>
</template>

<script setup>
import { computed, ref } from 'vue'
import { useQuasar, useMeta } from 'quasar'

useMeta({
  title: 'Deivid G. Mattos — Portfólio',
  meta: {
    description: { name: 'description', content: 'Portfólio full‑stack: Vue.js, Quasar, C#, PHP, Python, SQL Server, MySQL, Oracle.' }
  }
})

const $q = useQuasar()
const dark = $q.dark

function toggleDark () {
  dark.set(!dark.isActive)
}
function printPage () {
  window.print()
}

// SOCIAL
const social = [
  { icon: 'mdi-whatsapp', title: 'WhatsApp', href: 'https://api.whatsapp.com/send?phone=5527981539221&text=Ol%C3%A1%20Deivid' },
  { icon: 'mdi-email-outline', title: 'E-mail', href: 'mailto:deivid@dgmattos.com.br' },
  { icon: 'mdi-linkedin', title: 'LinkedIn', href: 'https://www.linkedin.com/in/deivid-mattos-77373516b/' },
  { icon: 'mdi-github', title: 'GitHub', href: 'https://github.com/dgmattos/' },
  { icon: 'mdi-earth', title: 'Site', href: 'https://dgmattos.com.br/' }
]

// STACKS (incluso Python e Oracle DB)
const favStack = [
  'Vue.js', 'Quasar', 'C#/.NET', 'PHP/Laravel'
]
const otherSkills = [
  'JavaScript', 'TypeScript (básico)', 'HTML', 'CSS', 'Python', 'SQL Server', 'MySQL', 'Oracle Database', 'WordPress', 'Docker', 'RabbitMQ', 'Git/GitLab', 'FastAPI', 'Flask'
]

// EXPERIÊNCIA ATUAL – corpo curto para o TJES
const tjesBody = 'Construção e evolução de sistemas judiciais com foco em performance, segurança e usabilidade. Integrações com serviços internos/externos, automações e relatórios.'

// PROJETOS (exemplos com os seus cases)
const projects = ref([
  { title: 'Acalanto', img: '/assets/acalantovix.b28100fa.png', desc: 'Site institucional com tema WordPress customizado.', tags: ['PHP', 'WordPress', 'MySQL'] },
  { title: 'AFVV', img: '/assets/academiadefutebol.ddcf58a4.png', desc: 'Agendamento de treinos para escolinha de futebol.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Causei o Bem', img: '/assets/causeiobem.2527b0db.png', desc: 'Doações online com gateway de pagamento e antifraude.', tags: ['Vue.js', 'C#', 'SQL Server'] },
  { title: 'Contabilweb', img: '/assets/contabilweb.ac3d6b97.png', desc: 'Integração de sistemas para relatórios e API gateway.', tags: ['Vue.js', 'Quasar', 'C#', 'SQL Server'] },
  { title: 'Corrida Vale', img: '/assets/quiz-corrida-vale.ec86fd95.png', desc: 'Quiz mobile para sorteio de brindes.', tags: ['Flutter'] },
  { title: 'DIMOB — Betha Espaço', img: '/assets/dimob-bethaespaco.e2c8b2ee.png', desc: 'Gestão e declaração DIMOB.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Distintivômetro', img: '/assets/distintivometro.e289b67b.png', desc: 'Totem interativo para destacar comportamentos.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Gincana Solidária', img: '/assets/gincanasolidaria2023.158d0a5f.png', desc: 'E‑commerce de cestas básicas com regras de negócio.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Giulliano Yin', img: '/assets/giullianoyin.06307916.png', desc: 'Site WordPress com tema customizado.', tags: ['PHP', 'WordPress', 'MySQL'] },
  { title: 'Jaque Show', img: '/assets/jaqueshow.41753634.png', desc: 'Quiz infantil web + ranking e fase bônus.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Jogo da Memória', img: '/assets/jogo-da-memoria-valores.845e9578.png', desc: 'Jogo da memória web e mobile.', tags: ['Vue.js', 'Quasar', 'MySQL'] },
  { title: 'Prêmio Mulher 2021/2023', img: '/assets/terceiropremiomulher.937d250e.png', desc: 'Inscrições e avaliação de projetos.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Qualylife Club', img: '/assets/qualylife.911ba06f.png', desc: 'Clube de assinaturas com integrações de saúde.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Sollo Brasil', img: '/assets/sollobrasil.577b9990.png', desc: 'Manutenção do site e plugins WordPress.', tags: ['PHP', 'WordPress', 'MySQL'] },
  { title: 'Stock Car — ArcelorMittal', img: '/assets/stockcararcelormittal.4631ce37.png', desc: 'Hotsite com quiz e sorteios.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'], link: 'https://liga.com.br/' },
  { title: 'Stock Car — Mobile', img: '/assets/stockcararcelormittal-mobile-quiz.cf9f5432.png', desc: 'Quiz mobile para sorteios.', tags: ['Vue.js', 'Quasar', 'Laravel', 'PHP', 'MySQL'] },
  { title: 'Vitrine de Imóveis', img: '/assets/vitrinebethaespaco.cb296bc3.png', desc: 'Display em tempo real com filtros e detalhes.', tags: ['Vue.js', 'Quasar', 'C#', 'SQL Server'] }
])

const search = ref('')
const filteredProjects = computed(() => {
  const term = search.value.trim().toLowerCase()
  if (!term) return projects.value
  return projects.value.filter(p => (
    p.title.toLowerCase().includes(term) ||
    p.desc.toLowerCase().includes(term) ||
    p.tags.join(' ').toLowerCase().includes(term)
  ))
})

// FORMAÇÃO (corrigindo grafias)
const formacao = [
  'Análise e Desenvolvimento de Sistemas — UCL — 2022',
  'LGPD — Fundamentos',
  'LGPD — Aplicada',
  'LGPD — Política de Privacidade',
  'PCI Standards for Corporate Professionals',
  'Secure Programming Foundation',
  'Modelagem Ágil de Processos',
  'Desenvolvimento iOS 11 — Swift 4',
  'Material Design para Android',
  'Vue — Fundamentos',
  'Vue — Criação de Interfaces',
  'ASP.NET Core 2, Angular & EF Core',
  'Angular — Fundamentos',
  'C# — ADO.NET',
  'C# — Entity Framework & LINQ'
]

// CONTATO (botões com rótulo)
const contatos = [
  { icon: 'mdi-whatsapp', label: '+55 27 98153‑9221', href: 'https://api.whatsapp.com/send?phone=5527981539221&text=Ol%C3%A1%20Deivid' },
  { icon: 'phone', label: 'Ligar', href: 'tel:+5527981539221' },
  { icon: 'email', label: 'deivid@dgmattos.com.br', href: 'mailto:deivid@dgmattos.com.br' }
]
</script>

<style scoped>
.container { max-width: 1100px; margin: 0 auto; padding-left: 16px; padding-right: 16px; }
.bg-page { background: linear-gradient(180deg, var(--q-dark-page, #0b0d10) 0%, rgba(0,0,0,0) 40%), var(--q-background); }
.bg-card { background: rgba(255,255,255,0.02); backdrop-filter: blur(6px); border-color: rgba(255,255,255,0.08); }
.min-h-card { min-height: 100%; }
@media print {
  .q-btn, .q-input, .q-avatar, footer { display: none !important; }
  .container { max-width: 100%; }
}
</style>
