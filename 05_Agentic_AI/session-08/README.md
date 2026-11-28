# Session 8 — MCP Weather Agent: Setup aur Execution Flow

Is demo mein pehle **MCP Inspector** se server ke tools aur prompt test karenge, phir **LangGraph + OpenAI client** se conversational weather agent run karenge.

## 1. Folder aur execution flow

```text
session-08/
├── README.md
├── code/
│   ├── weather_server.py   # FastMCP server: tools + prompt
│   ├── mcp_client.py       # LangGraph agent + MCP client
│   └── .env                # Local API keys
├── notes/                  # MCP concepts ke diagrams
└── restapi_vsjson_rpc.txt
```

```text
Part A: Server ko inspect karna
Browser (Inspector UI) → Inspector → stdio → weather_server.py
                                                ↓
                                         OpenWeatherMap API

Part B: Agent se conversation
User → mcp_client.py → OpenAI decides which tool to call
                            ↓
                      MCP tool adapter
                            ↓ stdio
                     weather_server.py → OpenWeatherMap API
                            ↓
                     Tool result → OpenAI → Final answer
```

`stdio` ka matlab server aur client standard input/output se MCP messages exchange karte hain. Is demo ka weather server HTTP port ya `/mcp` URL expose nahi karta. Inspector aur Python client apna server subprocess launch karte hain; server ko alag terminal mein pehle start karna zaroori nahi hai.

## 2. Prerequisites

- Python 3.11+ with `pip` and `venv`.
- Node.js with npm/npx. Neeche diye Inspector v1 command ke liye Node.js >=22.7.5 use karein.
- [OpenWeatherMap API key](https://home.openweathermap.org/api_keys): current weather aur forecast ke liye.
- OpenAI API key: LangGraph client ke liye. Inspector mein tools/prompt test karne ke liye OpenAI key ki zaroorat nahi hai.
- Packages download karne aur external API calls ke liye internet.

## 3. Environment setup

Repository root se:

```bash
cd 05_Agentic_AI/session-08/code
python3 -m venv .venv
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell mein virtual environment banane ke liye `python -m venv .venv` aur activate karne ke liye:

```powershell
.\.venv\Scripts\Activate.ps1
```

Dependencies install karein:

```bash
python -m pip install --upgrade pip
python -m pip install "mcp[cli]>=1.24,<2" requests openai python-dotenv langgraph langchain-openai langchain-core langchain-mcp-adapters typing-extensions
```

Yeh code MCP Python SDK ke v1 imports (`FastMCP`, `ClientSession`) use karta hai, isliye dependency mein `<2` rakha hai. Root ki `requirements.txt` mein is session ki saari dependencies nahi hain.

**Aage ke saare run commands `session-08/code/` folder se, activated environment mein chalayein.** Client `weather_server.py` ko relative path se launch karta hai.

## 4. API keys configure karein

`code/.env` file banayein; agar file already hai toh required entries add/update karein:

```dotenv
OPENAI_API_KEY=your_openai_api_key
OPENWEATHERMAP_API_KEY=your_openweathermap_api_key
```

`weather_server.py` aur `mcp_client.py` dono `load_dotenv()` call karte hain, isliye keys `.env` se automatically read hoti hain. Server `OPENWEATHERMAP_API_KEY` environment variable use karta hai; source code mein change nahi chahiye. Real keys README/source code mein paste ya commit na karein; repo mein `.env` ignored hai.

## 5. Part A — MCP Inspector se server test karein

Is walkthrough mein familiar tabs aur commands ke liye Inspector ki **v1 maintenance line** use ki gayi hai. Unversioned Inspector ab v2 hai aur uska UI/CLI differ kar sakta hai. [Official Inspector version guidance](https://github.com/modelcontextprotocol/inspector#readme).

### Inspector start command

`code/` folder mein:

```bash
npx -y @modelcontextprotocol/inspector@v1-latest python weather_server.py
```

Terminal mein printed browser link open karein (default UI: `http://localhost:6274`). Token wala full link use karein, agar terminal mein diya ho. Terminal running rehne dein.

Inspector connection settings:

| Field | Value |
| --- | --- |
| Transport Type | `STDIO` |
| Command | `python` |
| Arguments | `weather_server.py` |

**Connect** par click karein. Agar Python/dependency error aaye, Command field mein activated environment ke Python ka absolute path dein. Path nikalne ke liye:

```bash
python -c "import sys; print(sys.executable)"
```

### Tools tab: pehle API-free smoke check

**Tools → List Tools** karein. Teen tools dikhne chahiye:

| Tool | Input | Kya return karta hai |
| --- | --- | --- |
| `news_today` | No arguments / `{}` | Fixed demo news text; live news API nahi hai |
| `get_weather` | `{"locations": "Mumbai,in"}` | Current temperature, weather, feels-like, humidity, wind |
| `get_forecast` | `{"location": "Mumbai,in", "days": 3}` | Selected noon forecast entries; days code mein 1–5 tak clamp hote hain |

1. `news_today` select karke **Run Tool** karein. Yeh API key ke bina server connection verify karta hai.
2. `get_weather` ke **`locations`** field mein `Mumbai,in` daalein aur run karein.
3. `get_forecast` ke **`location`** mein `Mumbai,in`, **`days`** mein `3` daalein aur run karein.

Dhyan dein: `get_weather` mein parameter **`locations`** (plural) hai; `get_forecast` mein **`location`** (singular).

Successful weather response ka shape kuch aisa hoga (values sirf illustrative hain):

```json
{
  "location": "Mumbai",
  "weather": "scattered clouds",
  "temperature_celsius": "30°C",
  "feels_like_celsius": "33°C",
  "humidity": "70%",
  "wind_speed_mps": "4 m/s"
}
```

### Prompts tab

**Prompts → List Prompts → `compare_weather_prompt`** select karein:

```json
{
  "location_a": "Mumbai,in",
  "location_b": "Delhi,in"
}
```

**Get Prompt** se generated instructions inspect karein. Prompt fetch karne se weather tools automatically execute nahi hote; yeh comparison ke liye reusable instructions return karta hai.

Is server mein koi `@mcp.resource()` define nahi hai, isliye Resources empty/unsupported hona expected hai. Python client mein `load_mcp_tools()` tools load karta hai; comparison prompt automatically load nahi hota.

Inspector demo ke baad terminal mein **Ctrl+C** karein.

## 6. Part B — LangGraph MCP client run karein

API keys aur step 4 ka server change complete hone ke baad, same `code/` folder mein:

```bash
python mcp_client.py
```

Client khud `python weather_server.py` subprocess start karta hai. Inspector ki zaroorat is step mein nahi hai.

Expected startup:

```text
Weather MCP agent is ready.

You:
```

Example queries:

```text
What is the current weather in Mumbai, India?
Give me a 3-day weather forecast for Delhi, India.
Compare the current weather in Mumbai and Delhi.
```

Agent `gpt-4o-mini` use karta hai. Exit ke liye `exit`, `quit`, ya `q` type karein.

### Client ke andar ka flow

1. `stdio_client(server_params)` weather server start karta hai.
2. `ClientSession` + `session.initialize()` MCP handshake complete karte hain.
3. `load_mcp_tools(session)` server tools ko LangChain tools mein convert karta hai.
4. `llm.bind_tools(tools)` available tools model ko deta hai.
5. LangGraph flow: `START → chat_node → tool_node → chat_node → END`. Tool call ki zaroorat na ho toh chat node directly end kar sakta hai; multiple calls ke liye loop repeat hota hai.
6. `MemorySaver` aur same `thread_id` running process mein conversation history retain karte hain; restart par memory reset hoti hai.

## 7. Common issues

| Problem | Fix |
| --- | --- |
| `ModuleNotFoundError` | Virtual environment activate karke step 3 ki install command run karein. |
| `npx: command not found` / engine error | Compatible Node.js + npm install karein; `node --version` aur `npx --version` check karein. |
| `weather_server.py` not found | `cd 05_Agentic_AI/session-08/code` repository root se karein, phir run karein. |
| Weather API 401 / unable to fetch weather | `.env` weather key aur step 4 ka required code change check karein; provider par key active honi chahiye. Server/Inspector reconnect karein. |
| Forecast 404 | Valid city/country input try karein, jaise `Mumbai,in`. |
| OpenAI authentication / quota / model-access error | `OPENAI_API_KEY`, API billing/quota aur configured model access check karein. |
| Inspector proxy token error | Current terminal ka full browser URL open karein; zaroorat ho toh Configuration mein Proxy Session Token set karein. |
| `python weather_server.py` par terminal wait kar raha hai | Yeh stdio server ka expected behaviour hai. Ctrl+C karein aur Inspector ya client command se launch karein. |

## 8. Live class ka suggested order

**MCP diagrams → server decorators → Inspector connect → `news_today` → weather/forecast → prompt inspect → client run → LangGraph tool-call flow explain.**

References: [MCP Python SDK v1 setup](https://github.com/modelcontextprotocol/python-sdk/tree/v1.x), [Inspector v1 usage](https://github.com/modelcontextprotocol/inspector/blob/v1/main/README.md).
