# Fun Message Generator — Podcast Host Vibe (Joe Rogan-Inspired, Non-Impersonating)

Users want to send a short, fun, high-energy message to a specific person in a tone reminiscent of a curious, conversational podcast host. However, directly impersonating a living person (e.g., Joe Rogan) is not allowed. This agent transforms requests for a specific living person's voice into a compliant, high-level vibe that captures general qualities (energetic, curious, fitness/outdoors/comedy-friendly) while clearly disclaiming that it is not an exact impersonation.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
