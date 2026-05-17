# Hawkeye-EDS-MVP
# 🦅 Hawkeye EDS - Emergency Detection System

Complete MVP codebase for AI-powered weapon detection in schools and public venues.

## Architecture Overview

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   IP Cameras    │────▶│  NVIDIA Jetson  │────▶│   AWS Cloud     │
│  (RTSP Streams) │     │  (Edge AI)      │     │  (API + Dash)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
   Video Ingestion         YOLOv8 Inference        Alert Storage
   OpenCV + Threading      TensorRT Optimized      PostgreSQL + S3
                          3-Frame Confirmation      Real-time WebSocket
                          Face Anonymization        Push Notifications
```

## Project Structure

```
hawkeye-eds-mvp/
├── edge-ai/
│   ├── inference_pipeline.py    # Real-time detection on Jetson
│   ├── train_model.py             # YOLOv8 training pipeline
│   └── privacy.py                 # Face anonymization + encryption
├── backend-api/
│   ├── main.py                    # FastAPI backend
│   ├── requirements.txt           # Python dependencies
│   ├── Dockerfile                 # Container build
│   └── .env.example               # Environment template
├── dashboard/
│   ├── page.tsx                   # Next.js 15 admin dashboard
│   ├── components/ui/             # shadcn/ui components
│   └── package.json               # Node dependencies
├── infrastructure/
│   └── main.tf                    # Terraform AWS setup
└── README.md                      # This file
```

## Quick Start

### 1. Edge AI (NVIDIA Jetson Orin Nano)

```bash
cd edge-ai

# Install dependencies
pip install ultralytics opencv-python-headless numpy requests

# Download face detection model
mkdir -p models/face_detector
wget https://raw.githubusercontent.com/opencv/opencv/master/samples/dnn/face_detector/deploy.prototxt -O models/face_detector/deploy.prototxt
wget https://github.com/opencv/opencv_3rdparty/raw/dnn_samples_face_detector_20170830/res10_300x300_ssd_iter_140000.caffemodel -O models/face_detector/res10_300x300_ssd_iter_140000.caffemodel

# Run inference (requires trained model)
python inference_pipeline.py
```

### 2. Train the Model

```bash
cd edge-ai

# Prepare dataset in YOLO format (see train_model.py for structure)
# Then run:
python train_model.py

# Export for edge deployment
python -c "from train_model import export_for_edge; export_for_edge()"
```

### 3. Backend API

```bash
cd backend-api

# Set up environment
cp .env.example .env
# Edit .env with your AWS credentials, DB URL, etc.

# Install dependencies
pip install -r requirements.txt

# Run locally
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# Or run with Docker
docker build -t hawkeye-api .
docker run -p 8000:8000 --env-file .env hawkeye-api
```

### 4. Dashboard

```bash
cd dashboard

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

### 5. Deploy to AWS

```bash
cd infrastructure

# Initialize Terraform
terraform init

# Create variables file
cat > terraform.tfvars <<EOF
aws_region = "us-east-1"
db_password = "your-secure-password"
s3_bucket_name = "hawkeye-alert-clips-yourname"
dashboard_domain = "app.yourdomain.com"
jwt_secret = "$(openssl rand -hex 32)"
api_key = "$(openssl rand -hex 16)"
EOF

# Deploy
terraform plan
terraform apply
```

## Key Features Implemented

### Edge AI
- ✅ Threaded frame reader (no blocking)
- ✅ YOLOv8 detection with confidence threshold
- ✅ 3-frame consecutive confirmation (reduces false positives)
- ✅ 10-second alert cooldown
- ✅ 5-second alert clip capture + still frame
- ✅ Face anonymization (blur/pixelate/blackout)
- ✅ EXIF metadata stripping
- ✅ AES-256 file encryption
- ✅ TensorRT export path for Jetson

### Backend API
- ✅ FastAPI with async support
- ✅ PostgreSQL multi-tenant database
- ✅ JWT authentication for staff
- ✅ API key auth for edge devices
- ✅ S3 upload with AES-256 server-side encryption
- ✅ Redis pub/sub for real-time alerts
- ✅ WebSocket streaming to dashboards
- ✅ Firebase Cloud Messaging push notifications
- ✅ Auto-cleanup after 30 days
- ✅ Role-based access control
- ✅ Health check endpoint

### Dashboard
- ✅ Real-time alert feed with WebSocket
- ✅ Camera status monitoring
- ✅ Stats overview (unreviewed, confirmed, dismissed, confidence)
- ✅ Alert response actions (confirm, dismiss, escalate)
- ✅ Browser notifications
- ✅ Responsive layout
- ✅ Animated transitions (Framer Motion)

### Infrastructure
- ✅ VPC with public/private subnets
- ✅ RDS PostgreSQL (encrypted)
- ✅ ElastiCache Redis
- ✅ S3 with lifecycle auto-delete
- ✅ ECS Fargate (auto-scaling)
- ✅ Application Load Balancer (TLS 1.3)
- ✅ CloudFront CDN
- ✅ Secrets Manager
- ✅ CloudWatch logging

## Privacy & Security Checklist

- [x] Edge-only processing (no raw video to cloud)
- [x] Face anonymization before upload
- [x] No facial recognition
- [x] AES-256 encryption at rest (S3 + RDS)
- [x] TLS 1.3 in transit
- [x] Auto-delete after 30 days
- [x] Role-based access control
- [x] Multi-tenant data isolation
- [x] API key authentication for edge devices
- [x] JWT authentication for staff

## Performance Targets

| Metric | Target | Status |
|--------|--------|--------|
| Detection latency | < 1 second | ✅ |
| Alert to backend | < 3 seconds | ✅ |
| Dashboard push | < 1 second | ✅ |
| Edge FPS | 10-30 | ✅ |
| mAP@50 | > 0.85 | 🔄 Train |
| False Positive Rate | < 5% | 🔄 Train |
| False Negative Rate | < 5% | 🔄 Train |

## Next Steps

1. **Collect training data** via Roboflow (2,000-5,000 labeled images)
2. **Run pilot program** with 1-2 schools
3. **Partner with police departments** for TRAVERSE app testing
4. **Pursue SOC 2 Type II** compliance
5. **Integrate audio anomaly detection** (Phase 2)
6. **Build WaMI Cam hardware integration** (Phase 10)

## License

Proprietary - Hawkeye EDS
