# Meeting Transcripts Repository

## Overview

This repository serves as a data source for the [Retro Dashboard](https://github.com/AravindSarathChandraKumar/retro_dashboard) via Model Context Protocol (MCP), which is exposed using IBM Context Studio. It stores meeting transcripts from Slack and Teams that are used to generate retrospective reports.

## Purpose

The primary purpose of this repository is to:
- Store meeting transcripts generated throughout a sprint
- Provide source data for the Retro Dashboard UI via MCP
- Enable automated retrospective report generation
- Maintain a clean, sprint-based workflow for transcript management

## Current Workflow

### Manual Process (Current Version)

1. **Upload Transcripts**: Meeting transcripts from Slack/Teams are manually uploaded to the `transcripts/` folder
2. **Accumulation**: All transcripts generated throughout the sprint are stored in the single `transcripts/` folder
3. **JSON Generation**: Using Bob (AI assistant) with MCP, manually generate JSON data containing Rose-Thorn-Bud retrospective items from the transcripts
4. **Upload to UI**: Manually upload the generated JSON to the Retro Dashboard UI
5. **Interactive Review**: The UI displays the retrospective details interactively, allowing for discussion and editing
6. **Report Generation**: After team discussion and edits, generate the final retrospective report
7. **Manual Cleanup**: After the retro report is generated, the `transcripts/` folder should be manually emptied to prepare for the next sprint

## Repository Structure

```
meeting_transcripts/
├── transcripts/          # Contains all sprint meeting transcripts
└── README.md
```

## Usage

### Adding Transcripts

1. Export meeting transcripts from Slack or Teams
2. Save transcripts with descriptive filenames (e.g., `transcript_may17.txt`)
3. Upload files to the `transcripts/` folder

### Generating Retro Reports

1. Ensure all sprint transcripts are uploaded to the `transcripts/` folder
2. Use Bob (AI assistant) with MCP to manually generate JSON data containing Rose-Thorn-Bud retrospective items:
   - **Rose**: Positive events and achievements during the sprint
   - **Thorn**: Challenges and issues encountered
   - **Bud**: Opportunities and ideas for future improvement
3. Manually upload the generated JSON to the [Retro Dashboard](https://github.com/AravindSarathChandraKumar/retro_dashboard)
4. Review the interactive retrospective details displayed in the UI
5. Discuss with the team and edit items as needed
6. Generate the final retrospective report from the reviewed and edited data

### Post-Sprint Cleanup

After generating the retrospective report:
1. Archive or backup transcripts if needed
2. Empty the `transcripts/` folder
3. The folder is now ready for the next sprint's transcripts

## Future Enhancements

### Planned Automation Features

- **Automated Upload**: Direct integration with Slack/Teams to automatically upload transcripts to the repository
- **Automated Cleanup**: Post-retro automatic archival and cleanup of the `transcripts/` folder
- **Sprint Management**: Automated sprint cycle detection and folder management
- **Backup System**: Automatic archival of previous sprint transcripts before cleanup

## Integration

This repository integrates with:
- **Retro Dashboard**: [https://github.com/AravindSarathChandraKumar/retro_dashboard](https://github.com/AravindSarathChandraKumar/retro_dashboard)
- **IBM Context Studio**: Exposes the MCP (Model Context Protocol) to provide the data bridge between transcripts and the dashboard
- **Bob (AI Assistant)**: Used with MCP to manually generate JSON data from transcripts

## Contributing

As this repository evolves toward full automation, contributions are welcome for:
- Slack/Teams integration scripts
- Automated cleanup workflows
- Sprint management tools
- Documentation improvements

## License

[Bobuilder]

## Contact

[Bobuilder]