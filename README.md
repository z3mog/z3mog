<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:160d29,50:4c1d95,100:7c3aed&height=140&section=header&text=ZEMOG&fontSize=56&fontColor=f5f3ff&fontAlignY=38&desc=Desarrollador%20full-stack%20%C2%B7%20C%C3%B3rdoba%2C%20Argentina%20(UTC-3)&descAlignY=62&descSize=16" width="100%" alt="Banner Zemog" />

`handle en GitHub: z3mog (Zemog no estaba disponible)`

[![GitHub](https://img.shields.io/badge/GitHub-z3mog-120c1f?style=for-the-badge&logo=github&logoColor=c4b5fd&labelColor=090510)](https://github.com/z3mog)
[![Estado](https://img.shields.io/badge/Estado-Disponible-5b21b6?style=for-the-badge&labelColor=090510)](#sobre-mí)
[![Views](https://komarev.com/ghpvc/?username=z3mog&style=for-the-badge&label=VISITAS&color=7c3aed)](https://github.com/z3mog)

</div>

---

### Sobre mí

Soy **Ulises Gómez** — visualmente **Zemog**, en GitHub **`z3mog`**. Diseño y construyo productos web de punta a punta con interfaces rápidas, APIs confiables y código que un equipo pueda mantener.

- **Stack:** React · Astro · Node.js · TypeScript · Rust · Tauri
- **Enfoque:** Rendimiento, arquitectura limpia, herramientas CLI/desktop y trabajo remoto
- **Lema:** *Gómez al revés, código al derecho*

---

### Estadísticas y actividad

<details open>
<summary><b>Métricas generales, lenguajes y racha</b></summary>
<br>
<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=z3mog&show_icons=true&theme=tokyonight&hide_border=true&bg_color=090510&title_color=a78bfa&icon_color=c4b5fd&ring_color=7c3aed" height="165" alt="Stats de z3mog" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=z3mog&layout=compact&theme=tokyonight&hide_border=true&bg_color=090510&title_color=a78bfa" height="165" alt="Top lenguajes de z3mog" />

<br>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=z3mog&theme=tokyonight&hide_border=true&background=090510&ring=7c3aed&fire=a78bfa&currStreakLabel=e9d5ff" alt="Racha de commits de z3mog" />

<br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=z3mog&bg_color=090510&color=c4b5fd&line=7c3aed&point=e9d5ff&area_color=4c1d95&hide_border=true" width="100%" alt="Gráfico de actividad de z3mog" />

</div>
</details>

---

### `zemog.ts`

```ts
export class Zemog {
  readonly displayName = "Zemog";
  readonly githubHandle = "z3mog";
  readonly location = "Córdoba, Argentina" as const;
  readonly stack = ["React", "Astro", "Node.js", "TypeScript", "Rust"] as const;
  readonly motto = "Gómez al revés, código al derecho";

  build(target: string) {
    return { owner: this.displayName, handle: this.githubHandle, target, resilient: true };
  }
}
