```ts
const profile = {
  personal: {
    name: "LoMoCat",
    username: "LoMoCatAp",
  },

  skills: {
    languages: ["ArkTS", "TypeScript", "Java", "Kotlin", "Python", "C++"],
    frameworks: ["Electron", "Vue"],
    platforms: ["HarmonyOS"],
  },

  links: {
    github: "https://github.com/LoMoCatAp",
    blog: "https://lomocat.xyz/",
    bilibili: "https://space.bilibili.com/387724668",
    support: "https://ifdian.net/a/lomocat",
  },
} as const;

console.log(profile);
```
