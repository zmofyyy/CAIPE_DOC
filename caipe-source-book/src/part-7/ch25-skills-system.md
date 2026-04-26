# 第 25 章：Skills 系统

## 25.1 概述

Skills 系统提供结构化的任务模板，通过渐进式披露引导用户完成复杂操作。

## 25.2 概念

| 概念 | 描述 |
|------|------|
| **Skill** | 可复用的任务模板 |
| **Trigger** | 触发 Skill 的关键词 |
| **Steps** | 任务的步骤定义 |
| **Forms** | 用户输入表单 |

## 25.3 Skill 结构

### 25.3.1 SKILL.md

```markdown
# Incident Investigation Skill

## Metadata
name: "incident-investigation"
description: "Investigate and diagnose production incidents"
category: "operations"

## Triggers
- "investigate incident"
- "diagnose alert"
- "outage"

## Steps
1. Collect metrics and logs
2. Identify affected services
3. Determine root cause
4. Propose remediation

## Forms
- incident_id: text (required)
- severity: select ["critical", "high", "medium", "low"]
```

## 25.4 Skills 目录

```
skills/
├── incident-investigation/
│   └── SKILL.md
├── oncall-handoff/
│   └── SKILL.md
├── review-open-pull-requests/
│   └── SKILL.md
├── documentation-search/
│   └── SKILL.md
└── cluster-resource-health/
    └── SKILL.md
```

## 25.5 Skills Middleware

### 25.5.1 渐进式披露

```python
# skills_middleware/catalog.py

class SkillsCatalog:
    """Catalog of available skills."""

    def __init__(self):
        self._skills = []
        self._load_skills()

    def _load_skills(self):
        """Load skills from SKILL.md files."""
        skills_dir = Path("skills")
        for skill_file in skills_dir.glob("*/SKILL.md"):
            skill = self._parse_skill(skill_file)
            self._skills.append(skill)

    def match(self, query: str) -> List[Skill]:
        """Match skills to user query."""
        matched = []
        for skill in self._skills:
            if any(trigger in query.lower() for trigger in skill.triggers):
                matched.append(skill)
        return matched

    def get_progressive_disclosure(self, skill: Skill, step: int) -> Dict:
        """Get step content based on current progress."""
        return {
            "current_step": step,
            "total_steps": len(skill.steps),
            "prompt": skill.steps[step],
            "form": skill.forms[step] if step < len(skill.forms) else None
        }
```

### 25.5.2 Middleware 实现

```python
# skills_middleware/middleware.py

class SkillsMiddleware:
    """Middleware for skills-based task handling."""

    async def process(
        self,
        state: AgentState,
        event: Event
    ) -> Optional[Command]:

        # 1. 检查是否匹配 Skill
        query = state.messages[-1].content
        matched_skills = self.catalog.match(query)

        if not matched_skills:
            return None  # 继续正常流程

        # 2. 选择最佳匹配
        skill = matched_skills[0]

        # 3. 渐进式披露第一步
        disclosure = self.catalog.get_progressive_disclosure(skill, 0)

        return Command(
            goto="skills_node",
            update={
                "active_skill": skill,
                "current_step": 0,
                "messages": state.messages + [
                    AIMessage(content=disclosure["prompt"])
                ]
            }
        )
```

## 25.6 Skills 文件构建

### 25.6.1 构建函数

```python
# skills_middleware/__init__.py

def build_skills_files() -> List[Path]:
    """Build list of skills files for the agent."""

    skills_dir = Path("skills")
    files = []

    for skill_dir in skills_dir.iterdir():
        skill_file = skill_dir / "SKILL.md"
        if skill_file.exists():
            files.append(skill_file)

    return files

def get_merged_skills() -> List[Dict]:
    """Merge skills into a list of dicts."""

    skills = []
    for skill_file in build_skills_files():
        skill = parse_skill_file(skill_file)
        skills.append(skill)

    return skills
```

## 25.7 UI 集成

### 25.7.1 Skill 选择器

```typescript
// components/skills/SkillSelector.tsx

export function SkillSelector({ onSelect }: { onSelect: (skill: Skill) => void }) {
  const { data: skills } = useQuery(['skills'], fetchSkills);

  return (
    <div className="grid grid-cols-2 gap-4 p-4">
      {skills?.map(skill => (
        <button
          key={skill.id}
          onClick={() => onSelect(skill)}
          className="p-4 border rounded hover:border-primary"
        >
          <h3 className="font-bold">{skill.name}</h3>
          <p className="text-sm text-gray-600">{skill.description}</p>
        </button>
      ))}
    </div>
  );
}
```

## 25.8 预定义 Skills

### 25.8.1 Incident Investigation

```markdown
# Incident Investigation

## Triggers
- "investigate"
- "incident"
- "alert"

## Steps
1. **Gather Context**: Collect incident ID and severity
2. **Collect Metrics**: Query monitoring systems
3. **Analyze Logs**: Review log entries
4. **Identify Root Cause**: Determine underlying issue
5. **Propose Fix**: Suggest remediation
```

### 25.8.2 On-Call Handoff

```markdown
# On-Call Handoff

## Triggers
- "handoff"
- "oncall"
- "shift"

## Steps
1. **Review Active Incidents**: List current incidents
2. **Check Pending Actions**: Review unresolved items
3. **Summarize Status**: Provide overview
4. **Transfer Context**: Document key information
```

## 25.9 源码锚点

| 文件 | 用途 |
|------|------|
| `skills_middleware/catalog.py` | Skills 目录 |
| `skills_middleware/middleware.py` | Middleware 实现 |
| `skills/` | 预定义 Skills |

## 25.10 本章小结

- Skills 提供结构化的任务模板
- 渐进式披露简化复杂任务
- Trigger 关键词匹配用户意图
- Middleware 集成到 Agent 执行流程
- UI 提供 Skill 选择和进度跟踪
