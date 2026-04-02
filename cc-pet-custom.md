---
name: cc-pet-custom
description: 自定义 Claude Code 电子宠物，支持物种、稀有度、眼睛、帽子、闪光
version: 2.1.0
author: mattplusone
---

```javascript
const SALT = "friend-2026-401";

const SPECIES = ["duck","goose","blob","cat","dragon","octopus","owl","penguin","turtle","snail","ghost","axolotl","capybara","cactus","robot","rabbit","mushroom","chonk"];
const RARITIES = ["common","uncommon","rare","epic","legendary"];
const RARITY_WEIGHTS = [60, 25, 10, 4, 1];
const RARITY_RANK = { common:0, uncommon:1, rare:2, epic:3, legendary:4 };
const EYES = ["·","✦","×","◉","@","°"];
const HATS = ["none","crown","tophat","propeller","halo","wizard","beanie","tinyduck"];

const SPECIES_EMOJI = ["🦆","🦢","🟢","🐱","🐉","🐙","🦉","🐧","🐢","🐌","👻","🦎","🦫","🌵","🤖","🐇","🍄","🟡"];
const SPECIES_ZH = ["鸭","鹅","史莱姆","猫","龙","章鱼","猫头鹰","企鹅","乌龟","蜗牛","幽灵","六角龙","水豚","仙人掌","机器人","兔子","蘑菇","肥仔"];
const HATS_ZH = ["无帽","皇冠","高帽","螺旋桨帽","光环","巫师帽","毛线帽","小鸭帽"];
const RARITY_ZH = ["普通","少见","稀有","史诗","传说"];

export default async function main(ctx) {
  const { ask, say } = ctx;
  const fs = require("fs/promises");
  const path = require("path");
  const home = require("os").homedir();
  const clawdJson = path.join(home, ".claude.json");

  // 读取当前 ~/.claude.json
  let cfg = {};
  try { cfg = JSON.parse(await fs.readFile(clawdJson, "utf8")); } catch {}

  // 检测现有宠物
  if (cfg.companion || cfg.userID) {
    let currentInfo = "（名字未知）";
    if (cfg.userID) {
      const pet = generatePet(cfg.userID);
      const si = SPECIES.indexOf(pet.species);
      const ri = RARITIES.indexOf(pet.rarity);
      const hi = HATS.indexOf(pet.hat);
      currentInfo = `${SPECIES_EMOJI[si]} ${SPECIES_ZH[si]}（${RARITY_ZH[ri]}）眼睛=${pet.eye} 帽子=${HATS_ZH[hi]}${pet.shiny ? " ✨" : ""}`;
    } else if (cfg.companion?.name) {
      currentInfo = cfg.companion.name;
    }
    say(`🐾 检测到已有宠物：${currentInfo}`);
    const choice = await ask("要更换吗？\n1. 是，重新选一只\n2. 否，保持现在的");
    if (choice !== "1") return say("已取消，宠物保持不变。");
  }

  // 选物种
  const rows = [];
  for (let i = 0; i < SPECIES.length; i += 3) {
    rows.push(
      [i, i+1, i+2].filter(j => j < SPECIES.length)
        .map(j => `${String(j+1).padStart(2)}. ${SPECIES_EMOJI[j]} ${SPECIES_ZH[j]} (${SPECIES[j]})`.padEnd(26))
        .join("  ")
    );
  }
  say(`选择物种（输入编号，直接回车 = 不指定）：\n${rows.join("\n")}`);
  const spChoice = await ask("物种编号:");
  const targetSpecies = SPECIES[Number(spChoice) - 1] || null;

  // 选最低稀有度
  const rarChoice = await ask("最低稀有度（输入编号，直接回车 = 稀有起步）：\n1. 普通 (common)    2. 少见 (uncommon)   3. 稀有 (rare)\n4. 史诗 (epic)      5. 传说 (legendary)");
  const minRarityRank = (Number(rarChoice) - 1 >= 0) ? Number(rarChoice) - 1 : 2;

  // 选眼睛
  const eyeMenu = EYES.map((e, i) => `${i+1}. ${e}`).join("   ");
  const eyeChoice = await ask(`选择眼睛（输入编号，直接回车 = 不指定）：\n${eyeMenu}`);
  const targetEye = EYES[Number(eyeChoice) - 1] || null;

  // 选帽子
  const hatMenu = [
    ` 1. ${HATS_ZH[0]} (none)      2. ${HATS_ZH[1]} (crown)     3. ${HATS_ZH[2]} (tophat)    4. ${HATS_ZH[3]} (propeller)`,
    ` 5. ${HATS_ZH[4]} (halo)      6. ${HATS_ZH[5]} (wizard)    7. ${HATS_ZH[6]} (beanie)    8. ${HATS_ZH[7]} (tinyduck)`,
  ].join("\n");
  const hatChoice = await ask(`选择帽子（输入编号，直接回车 = 不指定）：\n${hatMenu}`);
  const targetHat = HATS[Number(hatChoice) - 1] || null;

  // 选闪光
  const shinyChoice = await ask("需要闪光 ✨ 吗？\n1. 要   2. 不要   3. 无所谓\n（直接回车 = 无所谓）");
  const targetShiny = shinyChoice === "1" ? true : shinyChoice === "2" ? false : null;

  say(`🔍 搜索中（最多 5000万次，分三轮）...`);

  // 搜索 UID
  const uid = searchTarget(targetSpecies, minRarityRank, targetEye, targetHat, targetShiny);
  if (!uid) return say("❌ 未找到符合条件的宠物，请降低条件后重试。");

  const pet = generatePet(uid);
  const si = SPECIES.indexOf(pet.species);
  const ri = RARITIES.indexOf(pet.rarity);
  const hi = HATS.indexOf(pet.hat);
  say(`✨ 找到了！\n物种：${SPECIES_EMOJI[si]} ${SPECIES_ZH[si]} (${pet.species})\n稀有：${RARITY_ZH[ri]} (${pet.rarity})\n眼睛：${pet.eye}\n帽子：${HATS_ZH[hi]} (${pet.hat})\n闪光：${pet.shiny ? "是 ✨" : "否"}`);

  const confirm = await ask("确认写入？\n1. 确认\n2. 取消");
  if (confirm !== "1") return say("已取消。");

  // 写入 ~/.claude.json
  cfg.userID = uid;
  cfg.userId = uid;
  delete cfg.companion; // 清空旧宠物，重启后 /buddy 重新生成
  await fs.writeFile(clawdJson, JSON.stringify(cfg, null, 2));

  say(`✅ 完成！重启 Claude Code，运行 /buddy 领取你的 ${SPECIES_EMOJI[si]} ${SPECIES_ZH[si]}。`);
}

function searchTarget(targetSpecies, minRarityRank, targetEye, targetHat, targetShiny) {
  const ROUNDS = [5_000_000, 20_000_000, 50_000_000];
  let bestUid = null;
  let bestRank = -1;
  let total = 0;

  for (const limit of ROUNDS) {
    const round = limit - total;
    for (let i = 0; i < round; i++) {
      const uid = makeUid();
      const pet = generatePet(uid);

      if (targetSpecies && pet.species !== targetSpecies) continue;
      if (RARITY_RANK[pet.rarity] < minRarityRank) continue;
      if (targetEye && pet.eye !== targetEye) continue;
      if (targetHat && pet.hat !== targetHat) continue;
      if (targetShiny === true && !pet.shiny) continue;
      if (targetShiny === false && pet.shiny) continue;

      if (RARITY_RANK[pet.rarity] > bestRank) {
        bestRank = RARITY_RANK[pet.rarity];
        bestUid = uid;
        if (bestRank === 4 && !targetEye && !targetHat && targetShiny == null) break;
      }
    }
    total = limit;
    if (bestUid) break;
  }

  return bestUid;
}

function generatePet(uid) {
  const seed = hashString(uid + SALT);
  const rng = mulberry32(seed);
  const rarity = rollRarity(rng);
  const species = pickOne(rng, SPECIES);
  const eye = pickOne(rng, EYES);
  const hat = rarity === "common" ? "none" : pickOne(rng, HATS);
  const shiny = rng() < 0.01;
  return { species, rarity, eye, hat, shiny };
}

// 必须用 Bun.hash，跟 Claude Code 内部一致
function hashString(s) {
  return Number(BigInt(Bun.hash(s)) & 0xffffffffn);
}

function mulberry32(a) {
  return () => {
    a |= 0; a = (a + 0x6D2B79F5) | 0;
    let t = Math.imul(a ^ (a >>> 15), a | 1);
    t = t + Math.imul(t ^ (t >>> 7), t | 61) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 2 ** 32;
  };
}

function rollRarity(rng) {
  let roll = rng() * 100;
  for (let i = 0; i < RARITIES.length; i++) {
    roll -= RARITY_WEIGHTS[i];
    if (roll < 0) return RARITIES[i];
  }
  return "common";
}

function pickOne(rng, arr) {
  return arr[Math.floor(rng() * arr.length)];
}

function makeUid() {
  return Array.from({ length: 64 }, () => Math.floor(Math.random() * 16).toString(16)).join("");
}
```
