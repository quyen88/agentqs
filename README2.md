# Panopticon - Hướng Dẫn Setup Chi Tiết

## Tổng Quan Dự Án

Panopticon là một nền tảng mô phỏng quân sự dựa trên web, tương thích với OpenAI Gym. Dự án bao gồm:

- **Backend (gym/)**: Môi trường BLADE (Battlefield Learning and Development Environment) cho AI và Reinforcement Learning
- **Frontend (client/)**: Giao diện web React với TypeScript để hiển thị và tương tác với mô phỏng

## Cấu Trúc Repository

```
panopticon/
├── gym/                          # Backend - Môi trường BLADE
│   ├── blade/                    # Core BLADE engine
│   │   ├── db/                   # Database models (UnitDb.py)
│   │   ├── engine/               # Game engine (weaponEngagement.py)
│   │   ├── envs/                 # Gymnasium environments
│   │   ├── mission/              # Mission logic
│   │   ├── scenarios/            # Predefined scenarios (SCS.json, etc.)
│   │   ├── units/                # Unit definitions
│   │   └── utils/                # Utility functions
│   ├── scripts/                  # Training and demo scripts
│   │   ├── stable_baselines/     # RL training scripts
│   │   └── simple_demo/          # Basic demos
│   └── setup.py                  # Python package setup
├── client/                       # Frontend - React Web App
│   ├── src/                      # Source code
│   │   ├── game/                 # Game logic (Game.ts, Scenario.ts)
│   │   ├── gui/                  # UI components
│   │   ├── scenarios/            # Frontend scenarios
│   │   └── utils/                # Utility functions
│   ├── package.json              # Node.js dependencies
│   └── vite.config.ts            # Vite build configuration
└── docs/                         # Documentation
```

## Yêu Cầu Hệ Thống

### Backend (gym/)
- **Python**: 3.12.3
- **pip**: Phiên bản mới nhất
- **RAM**: Tối thiểu 4GB (khuyến nghị 8GB+)
- **OS**: Linux, macOS, Windows

### Frontend (client/)
- **Node.js**: >=18.20.7 <=23.9.0
- **npm**: 9.6.3 || >=10.5.0 <=10.9.2
- **RAM**: Tối thiểu 2GB
- **Browser**: Chrome, Firefox, Safari (ES6+ support)

## Hướng Dẫn Setup Chi Tiết

### 1. Clone Repository

```bash
git clone https://github.com/Panopticon-AI-team/panopticon.git
cd panopticon
```

### 2. Setup Backend (gym/)

#### 2.1. Cài đặt Python Environment

```bash
# Tạo virtual environment (khuyến nghị)
python3.12 -m venv venv

# Kích hoạt virtual environment
# Linux/macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Cập nhật pip
pip install --upgrade pip
```

#### 2.2. Cài đặt BLADE Package

```bash
cd gym

# Cài đặt package cơ bản
pip install .

# HOẶC cài đặt với Gymnasium support (cho RL training)
pip install .[gym]

# HOẶC cài đặt editable mode (khuyến nghị cho development)
pip install -e .[gym]
```

#### 2.3. Kiểm tra cài đặt

```bash
# Kiểm tra Python package
python -c "import blade; print('BLADE installed successfully')"

# Kiểm tra Gymnasium environment
python -c "import gymnasium; from blade.envs import BladeEnv; print('Gymnasium environment ready')"
```

#### 2.4. Chạy Demo

```bash
# Chạy demo đơn giản
cd scripts/simple_demo
python demo.py

# Chạy training script (nếu đã cài gym)
cd ../stable_baselines
python train.py
```

### 3. Setup Frontend (client/)

#### 3.1. Cài đặt Node.js Dependencies

```bash
cd ../client

# Cài đặt dependencies
npm install

# Kiểm tra cài đặt
npm run lint
```

#### 3.2. Cấu hình Environment Variables

Tạo file `.env.local` trong thư mục `client/`:

```bash
# Development mode
VITE_ENV=development

# Auth0 configuration (nếu sử dụng)
VITE_AUTH0_DOMAIN=your-domain.auth0.com
VITE_AUTH0_CLIENT_ID=your-client-id
```

#### 3.3. Chạy Development Server

```bash
# Chạy development server
npm run start

# Hoặc chạy standalone mode
npm run standalone

# Build production
npm run build
```

Frontend sẽ chạy tại: http://localhost:3000

### 4. Kiểm tra Tích hợp

#### 4.1. Kiểm tra Backend

```bash
cd ../gym
python -c "
from blade.Game import Game
from blade.Scenario import Scenario
game = Game(current_scenario=Scenario())
print('Backend Game engine loaded successfully')
"
```

#### 4.2. Kiểm tra Frontend

```bash
cd ../client
npm run test
```

## Cấu Trúc Backend (BE)

### Core Components

- **Game.py**: Main game engine, quản lý game loop và state
- **Scenario.py**: Quản lý kịch bản mô phỏng
- **UnitDb.py**: Database cho các đơn vị quân sự
- **weaponEngagement.py**: Logic tương tác vũ khí

### Gymnasium Integration

- **blade/envs/blade.py**: Gymnasium environment wrapper
- **scripts/stable_baselines/**: Training scripts cho RL algorithms

### Scenarios

- **SCS.json**: South China Sea Strike scenario (mặc định)
- **default_scenario.json**: Kịch bản cơ bản
- **blank_scenario.json**: Kịch bản trống để tạo mới

## Cấu Trúc Frontend (FE)

### Core Components

- **Game.ts**: Frontend game logic, tương tác với backend
- **Scenario.ts**: Quản lý kịch bản ở frontend
- **ScenarioMap.tsx**: Component bản đồ chính

### UI Framework

- **Material-UI (MUI)**: Component library
- **OpenLayers**: Map rendering
- **React**: UI framework

### Build System

- **Vite**: Build tool và dev server
- **TypeScript**: Type safety
- **ESLint + Prettier**: Code quality

## Troubleshooting

### Backend Issues

```bash
# Nếu gặp lỗi shapely
pip uninstall shapely
pip install shapely==2.0.6

# Nếu gặp lỗi gymnasium
pip install gymnasium==0.29.1

# Kiểm tra Python version
python --version
```

### Frontend Issues

```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Check Node.js version
node --version
npm --version
```

### Common Issues

1. **Port 3000 đã được sử dụng**: Thay đổi port trong `package.json` scripts
2. **Python import errors**: Đảm bảo đã cài đặt package với `pip install -e .`
3. **Node.js version conflicts**: Sử dụng nvm để quản lý Node.js versions

## Development Workflow

### 1. Backend Development

```bash
cd gym
pip install -e .[gym]  # Editable mode
# Edit code...
# Test changes
python scripts/simple_demo/demo.py
```

### 2. Frontend Development

```bash
cd client
npm run start
# Edit code...
# Changes auto-reload
```

### 3. Testing

```bash
# Backend tests
cd gym
python -m pytest tests/  # nếu có tests

# Frontend tests
cd client
npm run test
npm run test:watch
```

## Deployment

### Backend Deployment

```bash
cd gym
pip install .[gym]
# Deploy Python package
```

### Frontend Deployment

```bash
cd client
npm run build
# Deploy dist/ folder
```

## Liên Hệ và Hỗ Trợ

- **Discord**: https://discord.gg/gtUZAbbV
- **Documentation**: https://docs.panopticon-ai.com/
- **Platform**: https://app.panopticon-ai.com/

## License

Dự án được cấp phép theo [Apache License 2.0](LICENSE).
