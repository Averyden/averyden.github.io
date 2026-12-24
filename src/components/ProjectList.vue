<template>
  <h2 id="infoTitle" class="titleMargin">
    <b style="color: slateblue; margin-bottom: 10px">Projects:</b>
  </h2>
  <div class="scrollable-content">
    <ProjectCard v-for="project in projects" :key="project.name" :project="project" />
    <div class="extraInfo">
      not all of my projects are listed here.
      <br />
      feel free to visit my

      <a href="https://github.com/Averyden" target="_blank" class="inlineLink">[github]</a> to see
      further projects i am working on (｡･∀･)ﾉﾞ
    </div>
  </div>
</template>

<script setup lang="ts">
import ProjectCard from './ProjectCard.vue'
import { Languages } from '@/types/languageEnums'
import projectsJson from '@/data/projects.json'

interface Project {
  name: string
  description: string
  repo: string
  demo?: string
  icon: string
  langs: Languages[]
}

type LanguageName = keyof typeof Languages

const projects: Project[] = projectsJson.map((project) => ({
  ...project,
  langs: project.langs.map((lang) => Languages[lang as LanguageName]),
}))
</script>
