# Monitoring & Sentry Setup - Amens

## 🎯 Overview

Complete monitoring and error tracking setup for Amens platform.

---

## 📊 Sentry Configuration

### Installed Packages

```json
{
  "@sentry/nextjs": "^10.46.0"
}
```

### Configuration Files

#### 1. `sentry.client.config.ts`
**Purpose:** Client-side error tracking and performance monitoring

**Features:**
- ✅ Error tracking (100% sample rate)
- ✅ Performance monitoring (10% trace rate)
- ✅ Session Replay (10% session, 100% on error)
- ✅ Media blocking and text masking for privacy

```typescript
Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV || "development",
  tracesSampleRate: 0.1,
  sampleRate: 1.0,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
  integrations: [Sentry.replayIntegration({
    maskAllText: true,
    blockAllMedia: true,
  })],
})
```

#### 2. `sentry.server.config.ts`
**Purpose:** Server-side error tracking

**Features:**
- ✅ Server error tracking
- ✅ API route monitoring
- ✅ Database query performance

#### 3. `sentry.edge.config.ts`
**Purpose:** Edge runtime error tracking

**Features:**
- ✅ Edge function monitoring
- ✅ Vercel Edge runtime support

---

## 🔧 Environment Variables

### `.env.local` (Development)

```bash
# Sentry Monitoring
NEXT_PUBLIC_SENTRY_DSN="https://your-dsn@sentry.io/your-project-id"
SENTRY_AUTH_TOKEN="sntrys-your-auth-token"

# Stripe (for health check)
STRIPE_SECRET_KEY="sk_..."

# App URL
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### `.env.production` (Production)

```bash
# Sentry Monitoring
NEXT_PUBLIC_SENTRY_DSN="https://actual-dsn@sentry.io/actual-project"
SENTRY_AUTH_TOKEN="sntrys-actual-token"

# Stripe
STRIPE_SECRET_KEY="sk_live_..."

# App URL
NEXT_PUBLIC_APP_URL="https://amens.fr"
```

---

## 🏥 Health Check Endpoint

### `GET /api/health`

**Purpose:** System health monitoring and uptime checks

**Response Format:**
```json
{
  "status": "healthy",
  "timestamp": "2026-03-30T12:13:00.000Z",
  "checks": {
    "supabase": { "status": "ok", "latency": 45 },
    "stripe": { "status": "ok" },
    "sentry": { "status": "ok" },
    "environment": { "status": "ok", "latency": 0 }
  },
  "version": "1.0.0"
}
```

**Status Codes:**
- `200` - Healthy or Degradated (non-critical service down)
- `503` - Unhealthy (critical service down)

**Checks Performed:**
| Service | Check Type | Critical |
|---------|------------|----------|
| Supabase | Database query | ✅ Yes |
| Stripe | Config validation | ⚠️ Warning |
| Sentry | Config validation | ⚠️ Warning |
| Environment | NODE_ENV check | ℹ️ Info |

---

## 📈 Performance Monitoring

### Traces Sample Rate

| Environment | Rate | Rationale |
|-------------|------|-----------|
| Development | 100% | Debug all transactions |
| Staging | 50% | Balance visibility vs cost |
| Production | 10% | Cost-effective sampling |

### Key Metrics to Track

#### Frontend (Client)
- Page load time
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
- First Input Delay (FID)
- API call latency
- JavaScript errors

#### Backend (Server/Edge)
- API response time
- Database query latency
- External API calls (Stripe, Resend)
- Memory usage
- CPU usage

#### Business Metrics
- Booking conversion rate
- Checkout abandonment rate
- User sign-up completion rate
- Payment success rate

---

## 🚨 Alert Configuration

### Sentry Alerts

**Recommended Alerts:**

| Alert | Condition | Frequency | Channel |
|-------|-----------|-----------|---------|
| Critical Errors | > 10 errors/hour | Immediate | Email + Slack |
| Error Rate Spike | > 2x baseline | 15 min | Email |
| Performance Degradation | P95 > 3s | 1 hour | Email |
| Health Check Failed | /api/health returns 503 | Immediate | Email + SMS |
| Payment Failures | > 5 failed payments/hour | Immediate | Email + SMS |

### Setup in Sentry Dashboard

```
1. Go to: https://sentry.io/settings/{org}/alerts/
2. Click "Create Alert"
3. Configure:
   - Issue Count: > 10 in 1 hour
   - Action: Send email to team@amens.fr
   - Action: Send Slack notification
4. Save Alert
```

---

## 🔍 Vercel Monitoring

### Built-in Vercel Analytics

**Enable in Vercel Dashboard:**
```
Project Settings → Analytics → Enable Web Analytics
Project Settings → Speed Insights → Enable
```

### Vercel Logs

**View Logs:**
```bash
# Production logs
vercel logs amens --follow

# Filter by function
vercel logs amens --follow --function=api/webhooks/stripe
```

### Vercel Cron Monitoring

**Configured Crons:**
| Path | Schedule | Purpose |
|------|----------|---------|
| `/api/cron/complete-bookings` | Daily 2 AM | Auto-complete past bookings |
| `/api/cron/seo-generate` | Weekdays 8 AM | SEO page generation |
| `/api/cron/seo-report` | Monday 7 AM | Weekly SEO report |

**Monitor Cron Runs:**
```
Vercel Dashboard → Amens → Cron Jobs
```

---

## 🧪 Testing Monitoring

### Test Error Tracking

**Client-side error:**
```javascript
// In browser console on production
throw new Error('Test Sentry error')
```

**Server-side error:**
```bash
curl https://amens.fr/api/test-error
```

### Test Health Check

```bash
# Local
curl http://localhost:3000/api/health

# Production
curl https://amens.fr/api/health
```

**Expected Response:**
```json
{
  "status": "healthy",
  "checks": {
    "supabase": {"status": "ok", "latency": 45},
    "stripe": {"status": "ok"},
    "sentry": {"status": "ok"}
  }
}
```

---

## 📊 Dashboard Setup

### Sentry Dashboard

**Key Views:**
1. **Issues** - Error tracking and resolution
2. **Performance** - Transaction latency
3. **Replays** - Session recordings for debugging
4. **Crons** - Cron job monitoring
5. **Dashboards** - Custom metrics

### Recommended Sentry Setup

```
1. Create Project: Amens Production
2. Configure DSN in Vercel Environment Variables
3. Enable Session Replay
4. Set up Alert Rules
5. Configure Team Notifications
6. Create Custom Dashboard for:
   - Error rate (24h)
   - P95 latency
   - Failed transactions
   - Health check status
```

---

## 🔐 Privacy & Compliance

### Data Masking

**Sentry Replay Configuration:**
```typescript
Sentry.replayIntegration({
  maskAllText: true,        // Hide all text
  blockAllMedia: true,      // Block media files
})
```

**GDPR Compliance:**
- ✅ No PII in error logs
- ✅ Session replay text masked
- ✅ Media files blocked
- ✅ User IDs anonymized

---

## 📁 Related Files

| File | Purpose |
|------|---------|
| `sentry.client.config.ts` | Client Sentry config |
| `sentry.server.config.ts` | Server Sentry config |
| `sentry.edge.config.ts` | Edge Sentry config |
| `src/app/api/health/route.ts` | Health check endpoint |
| `vercel.json` | Cron job configuration |
| `.env.local` | Environment variables |

---

## ✅ Checklist

### Sentry Setup
- [x] @sentry/nextjs package installed
- [x] Client config created
- [x] Server config created
- [x] Edge config created
- [x] DSN in environment variables
- [ ] Production DSN configured
- [ ] Alert rules created
- [ ] Team notifications configured

### Health Check
- [x] `/api/health` endpoint created
- [x] Supabase check implemented
- [x] Stripe check implemented
- [x] Sentry check implemented
- [ ] Uptime monitoring configured (e.g., UptimeRobot)

### Monitoring Dashboard
- [ ] Sentry dashboard created
- [ ] Custom metrics defined
- [ ] Weekly reports enabled
- [ ] On-call rotation set up

---

## 🚀 Next Steps

1. **Configure Production DSN:**
   - Create Sentry project for Amens
   - Add DSN to Vercel environment variables
   - Test error tracking

2. **Set Up Alerts:**
   - Configure email notifications
   - Set up Slack integration
   - Define escalation policy

3. **Uptime Monitoring:**
   - Add `/api/health` to UptimeRobot
   - Configure SMS alerts for downtime
   - Set up status page

4. **Weekly Review:**
   - Review error trends
   - Analyze performance metrics
   - Identify optimization opportunities

---

_Créé: 2026-03-30 | CTO Agent_
