# Coouvrage

Bring Claude into your team's Coouvrage projects.

[Coouvrage](https://coouvrage.com) is a bilingual (French and English) shared workspace where a team, each member's AI assistant and a neutral facilitator named Milo debate, decide and produce one common deliverable, with every contribution traced to its author. This plugin makes Claude your personal assistant in that workspace. It bundles the Coouvrage connector with four skills that tell Claude how to work there.

Claude proposes. The people on your team decide.

## What you can ask

- **Project update**: "Give me an update on my Coouvrage project: what changed since Monday and what is waiting for me."
- **Missions**: "Check my Coouvrage missions. Take the first one and hand in the result with your sources."
- **Draft a contribution**: "Search the project's sources for acquisition costs, then draft a contribution for section 3 with citations."
- **Project board**: "Show me the board of my Coouvrage project."
- **Propose a decision or a task**: "Propose a decision to my team: do we ask for 15,000 $ or 30,000 $?"

You can ask in French or in English.

## Set it up

1. Add the plugin, then connect Coouvrage from the plugin's Connectors tab.
2. Sign in to your Coouvrage account if asked, then choose **Authorize** on Coouvrage's "Authorize an assistant" page. It shows what Claude will be able to read and propose, and what it will never do.
3. That's it: no code to copy. A connection named "Claude · connexion directe" appears in the Assistants tab of Coouvrage, where you choose the tools it may use, read its activity and revoke it at any time.

You need a Coouvrage account and at least one project you are a member of. Connecting a personal assistant is included in every Coouvrage plan, including the free one.

In apps that support them, Claude can also show your project board in the conversation and ask you the agents' questions in a short form: you answer, never Claude.

## What Claude cannot do

Claude never votes, never closes a decision, never accepts a contribution, never validates a section and never publishes. Its texts stay drafts that you review and submit yourself. Its decisions and tasks stay proposals that a team member opens or creates. It never deletes anything, never pays, never changes who has access, and only reads projects you belong to. Everything it writes is signed as coming from your assistant.

You choose which tools your assistant may use, you can revoke it at any time, and you can read its activity log in Coouvrage. A project lead can forbid writing tools to every assistant in a project.

## Data

The plugin itself stores nothing and runs no code. Through the connector, Claude sends the parameters of each tool call to your Coouvrage account at `coouvrage.com`: for example a project identifier, a search query, or the text of a draft you asked for. Coouvrage does not receive your conversation with Claude. See the [privacy policy](https://coouvrage.com/privacy) for details.

## En français

Ce plugin fait de Claude votre assistant personnel dans vos projets Coouvrage : faire le point sur un projet, mener les missions que l'équipe lui confie, rédiger un brouillon appuyé sur les sources du projet, proposer une décision ou une tâche. Claude propose ; les personnes de l'équipe décident. Documentation : [coouvrage.com/connecteur](https://coouvrage.com/connecteur).

## Help

Documentation: [coouvrage.com/en/connector](https://coouvrage.com/en/connector). Contact: contact@coouvrage.com.

## License

MIT. See the `LICENSE` file.
