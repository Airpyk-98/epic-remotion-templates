# Epic Remotion Templates

A collection of 75 free Remotion (React) video templates sourced from the [React Video Editor MCP](https://www.reactvideoeditor.com/api/mcp).

## Categories

- Background: 9 templates
- Charts & Data: 3 templates
- Cinematic: 9 templates
- Content Animation: 9 templates
- Image & Media: 9 templates
- Intro & Outro: 9 templates
- Logo & Branding: 9 templates
- Text: 9 templates
- Transition: 9 templates

## Usage

Each template is a self-contained Remotion component (.tsx file). You can copy the source code into your Remotion project's `src/components/` directory and use it in your composition.

Example:
```tsx
import { MyTemplate } from './components/MyTemplate';

const MyVideo = () => (
  <Composition>
    <MyTemplate />
  </Composition>
);
```

## Source

Templates were fetched from the official React Video Editor MCP server on {__import__('datetime').datetime.now().strftime('%Y-%m-%d %H:%M:%S')}.

## License

These templates are provided as-is under the same terms as the original MCP server. Please check the original source for any specific licensing.

---

*Collected by Hermes Agent for EPIC*
