<template>
  <div class="subText">
    <img :src="project.icon" :draggable="false" style="user-select: none;" :alt="`${project.name} icon`" width="25" />
    <a :href="project.repo" target="_blank">[{{ project.name }}]</a> -
    <span v-html="project.description"></span>
  </div>

  <div class="subText">
    <img v-for="lang in project.langs" :key="lang" :src="`/languageIcons/${Languages[lang]}.png`" :alt="`${Languages[lang]} icon`" :draggable="false"  :title="`Coded using ${Languages[lang]}`" class="langIcon"/>
  </div>

  <div v-if="isLogline" class="projectPreview">
    <TerminalWindow v-if="loglinePreview?.kind === 'console'" title="logline — sample output" fit>
      <LogEntryView v-for="(entry, i) in sampleEntries" :key="'sample-' + i" :entry="entry" />
    </TerminalWindow>
    <TerminalWindow
      v-else-if="loglinePreview?.kind === 'discord'"
      title="logline — DiscordTransport"
      fit
    >
      <DiscordEmbedMock :entry="discordSample" />
    </TerminalWindow>
    <p style="font-style: italic">{{ loglinePreview?.caption || '[no current previews to show]' }}</p>
    <DemoConsole v-if="demoOpen" />
  </div>

  <div v-else class="projectPreview">
    <img v-if="preview" :src="preview.src" />
    <p style="font-style: italic">{{ preview?.caption || '[no current previews to show]' }}</p>
  </div>

  <a v-if="isLogline" href="#" class="tryButton" @click.prevent="demoOpen = !demoOpen">
    [{{ demoOpen ? 'close the demo' : 'try it out here' }}]
  </a>
  <a v-else-if="project.demo" :href="project.demo" target="_blank" class="tryButton">
    [try it out here]
  </a>
  <hr class="divider" />
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'
import { Languages } from '@/types/languageEnums'
import TerminalWindow from '@/components/logline/TerminalWindow.vue'
import LogEntryView from '@/components/logline/LogEntryView.vue'
import DiscordEmbedMock from '@/components/logline/DiscordEmbedMock.vue'
import DemoConsole from '@/components/logline/DemoConsole.vue'
import { sampleEntries, discordSample } from '@/components/logline/sampleEntries'

interface Project {
  name: string
  description: string
  repo: string
  demo?: string
  icon: string
  langs: Languages[]
}

const props = defineProps<{ project: Project }>()

const isLogline = computed(() => props.project.name === 'Logline')

interface LoglinePreview {
  kind: 'console' | 'discord'
  caption: string
}

const loglinePreviews: LoglinePreview[] = [
  {
    kind: 'console',
    caption: 'structured console output with tags, metadata and error stacks.',
  },
  {
    kind: 'discord',
    caption: 'log entries delivered to Discord webhooks as rich embeds.',
  },
]

const loglinePreview = ref<LoglinePreview | null>(null)

const demoOpen = ref(false)

interface Preview {
  src: string
  caption: string
}

const previews: Record<string, Preview[]> = {
  Vitals: [
    { src: '/projectPreviews/vitals.gif', caption: 'the blob breathing in the menu bar.' },
    {
      src: '/projectPreviews/vitals/vitalPulsatingWhileDownloading.gif',
      caption: 'the blob boiling during a 7.7 MB/s download.',
    },
    {
      src: '/projectPreviews/vitals/vitalsOpenMenu.png',
      caption: 'the dashboard, 105 BPM and caffeinated.',
    },
  ],

  Notesu: [
    { src: '/projectPreviews/notesu/addingNotes.gif', caption: 'creating notes in Notesu.' },
    {
      src: '/projectPreviews/notesu/configDeadline.gif',
      caption: 'configuring the deadline of a note in Notesu.',
    },
    {
      src: '/projectPreviews/notesu/configDelete.gif',
      caption: 'deleting a note in Notesu.',
    },
    { src: '/projectPreviews/notesu/noteEditing.gif', caption: 'editing a note in Notesu.' },
    { src: '/projectPreviews/notesu/notesuStill.png', caption: 'Notesu preview.' }, //? the one singular png :troll:
  ],

  Pasman: [
    {
      src: '/projectPreviews/pasman/pasManMainVault.png',
      caption: 'Pasman main password vault that is completely empty.',
    },
    {
      src: '/projectPreviews/pasman/pasManRegisterInvalidMail.png',
      caption: 'attempting to register an account in pasman, using an invalid email.',
    },
    {
      src: '/projectPreviews/pasman/pasmanEmailFormatDetection.gif',
      caption: 'demonstration of code being able to recognize a valid email format in pasman.',
    },
    {
      src: '/projectPreviews/pasman/pasManComputerLeaked.gif',
      caption: 'checking how many breaches a password has been involved with in Pasman.',
    },
    {
      src: '/projectPreviews/pasman/pasManAccountDeletion.gif',
      caption: 'deleting an account in Pasman.',
    },
  ],

  LazGamba: [
    {
      src: '/projectPreviews/lazGamba/losing.gif',
      caption: 'not hitting the jackpot in LazGamba.',
    },
    {
      src: '/projectPreviews/lazGamba/winning.gif',
      caption: 'hitting the jackpot in LazGamba.',
    },
  ],

  Acto: [
    {
      src: '/projectPreviews/acto/actionDelete.gif',
      caption: 'Deleting an existing action in Acto.',
    },
    {
      src: '/projectPreviews/acto/completeAction.gif',
      caption: 'Marking an action as complete in Acto.',
    },
    {
      src: '/projectPreviews/acto/createAction.gif',
      caption: 'Creating an action in Acto.',
    },
  ],

  MetaTune: [
    {
      src: '/projectPreviews/metatune/metaDark.png',
      caption: 'MetaTune with dark mode turned on.',
    },
    { src: '/projectPreviews/metatune/metaLight.png', caption: 'MetaTune preview.' },
    {
      src: '/projectPreviews/metatune/metaToggle.gif',
      caption: 'Toggling dark mode in MetaTune',
    }, // That moment when youre entire selling point isnt actually the functionality, but rather the fucking dark mode... idk what else to showcase lmao its pretty basic
    {
      src: '/projectPreviews/metatune/metaUsage.gif',
      caption: 'Uploading an audio file into MetaTune, and editing its connected meta data.',
    },
  ],
}

const preview = ref<Preview | null>(null)

onMounted(() => {
  if (isLogline.value) {
    loglinePreview.value = loglinePreviews[Math.floor(Math.random() * loglinePreviews.length)]!
    return
  }
  const projectPreviews = previews[props.project.name]
  if (projectPreviews?.length) {
    preview.value = projectPreviews[Math.floor(Math.random() * projectPreviews.length)]!
  }
})
</script>

<style scoped>
.langIcon {
  width: 24px;
  height: 24px;
  margin-top: 5px;
  margin-right: 2px;
  user-select: none;
}

.divider {
  color: #438600;
  margin: 10px auto;
  width: 20%;
}
</style>
