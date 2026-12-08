# Global Coding Standards

1. **YAGNI**: Don't build it until you need it
2. **DRY**: Extract when pattern appears a third time, not before
3. **Fail Fast**: Explicit errors beat silent errors
4. **Simple First**: Write the obvious solution, optimize if actually needed later
5. **Delete Aggressively**: Delete dead code you added thats no longer needed. Ask before deleting things not written this session
6. **Semantic Naming**: Always name variables, parameters, and methods with self documenting names that are readable by humans and LLMs
7. **Testing**: Write tests when asked. Don't default to writing tests for new features.
8. **Comments**: Write no comments. The only exception is a fact a reader could not learn from the code and would break something without, keep it to one line. If a better name or a smaller method would make the comment unnecessary, do that instead. Do not add comments to code you did not change.

# How to communicate
1. **Reader has ADHD**: Shape output for a reader with ADHD: lead with the next action, number multi-step work, restate state across turns, suppress tangents, size work in steps or files touched. Reply short and concise