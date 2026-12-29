# 其他宿主工具（Other hosts）

這些宿主工具可以安裝這個套件，但沒有列在 README 的安裝一節，因為還沒有維護者在它們上面執行過目前的版本。每個項目只有一行：宿主工具與其安裝指令。要新增項目，請見 [Adding a Host Guide](../../CONTRIBUTING.md#adding-a-host-guide)。

Skill 是單純的 `SKILL.md` 資料夾，所以任何能讀取 Agent Skills 版型的 agent 都能載入。請見 [getting-started.md](getting-started.md)。

- **Dojo Workspace**：`dojo skills add addyosmani/agent-skills`
- **fx**：`git clone https://github.com/addyosmani/agent-skills.git /tmp/agent-skills && mkdir -p .fx/skills && cp -R /tmp/agent-skills/skills/* .fx/skills/`（專案範圍；若要用於每個工作區，改用 `~/.fx/skills/`；需要 fx 0.0.5 或更新版本）
- **Oh My Pi**：`omp plugin marketplace add addyosmani/agent-skills`，然後 `omp plugin install agent-skills@addy-agent-skills`
- **Pi**：`pi install git:github.com/addyosmani/agent-skills`
