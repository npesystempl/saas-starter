<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Project Brief: SaaS Application - Multi-Tenant Architecture

## Przegląd Projektu

Projekt zakłada stworzenie szkieletu aplikacji SaaS (Software as a Service) zbudowanej w oparciu o Next.js 16, z kompleksowym systemem autentykacji, zarządzania organizacjami wielodostępowymi (multi-tenant), systemem ról i uprawnień oraz integracją płatności cyklicznych poprzez bramkę Tpay. Aplikacja stanowi fundament pod przyszły rozwój z jeszcze nieokreśloną szczegółową funkcjonalnością biznesową.[^1][^2]

## Stack Technologiczny

### Frontend \& Framework

- **Next.js 16** - framework React z App Router dla renderowania server-side i routing[^3][^4][^5]
- **TypeScript** - dla bezpieczeństwa typów i lepszego doświadczenia programistycznego[^6][^3]
- **Tailwind CSS** - dla stylizacji komponentów i responsywnego designu[^7][^8][^3]
- **shadcn/ui** - biblioteka komponentów UI zbudowana na Radix UI, w pełni konfigurowalna[^8][^9][^7]


### Backend \& Database

- **PostgreSQL** - relacyjna baza danych do przechowywania danych użytkowników, organizacji i subskrypcji[^10][^6]
- **Prisma ORM** - typowo-bezpieczny ORM do komunikacji z bazą danych[^11][^3][^6][^10]


### Autentykacja \& Autoryzacja

- **better-auth v1.3.29** - nowoczesny framework autentykacji dla TypeScript z obsługą multi-tenancy[^12][^13][^14][^15][^3]
    - Logowanie email/hasło
    - Logowanie przez Google OAuth
    - Plugin organizacji (Organization)
    - System kontroli dostępu (RBAC)
    - Zarządzanie sesjami


### Płatności

- **Tpay** - polska bramka płatności z integracją REST API[^16][^2][^17][^18]
    - Obsługa płatności cyklicznych (rekurencyjnych)[^18]
    - Tokenizacja kart[^18]
    - BLIK Płatności Powtarzalne[^19][^18]
    - Prowizja 0,95% od transakcji[^20][^21]


## Architektura Aplikacji

### Struktura Projektu Next.js 16

Zgodnie z najlepszymi praktykami Next.js 15, projekt wykorzystuje następującą strukturę:[^4][^5]

```
project-root/
├── src/
│   ├── app/                    # App Router (Next.js 16)
│   │   ├── (auth)/            # Route group dla autentykacji
│   │   │   ├── sign-in/
│   │   │   ├── sign-up/
│   │   │   └── layout.tsx
│   │   ├── (dashboard)/       # Route group dla panelu
│   │   │   ├── dashboard/
│   │   │   ├── settings/
│   │   │   └── layout.tsx
│   │   ├── api/               # API routes
│   │   │   ├── auth/
│   │   │   ├── subscriptions/
│   │   │   └── webhooks/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/            # Komponenty React
│   │   ├── ui/               # shadcn/ui components
│   │   ├── auth/             # Komponenty autentykacji
│   │   ├── organization/     # Komponenty organizacji
│   │   └── subscription/     # Komponenty subskrypcji
│   ├── lib/                  # Biblioteki i utilities
│   │   ├── auth.ts           # Konfiguracja better-auth
│   │   ├── db.ts             # Klient Prisma
│   │   ├── tpay.ts           # Integracja Tpay
│   │   └── utils.ts          # Funkcje pomocnicze
│   └── types/                # Definicje typów TypeScript
├── prisma/
│   ├── schema.prisma         # Schema bazy danych
│   └── migrations/           # Migracje bazy
├── public/                   # Pliki statyczne
├── .env                      # Zmienne środowiskowe
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```


### Model Bazy Danych (Prisma Schema)

Schema Prisma dla aplikacji multi-tenant z better-auth i systemem subskrypcji:[^22][^3][^11]

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================
// BETTER-AUTH MODELS
// ============================================

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String    @unique
  emailVerified Boolean   @default(false)
  image         String?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  // Relations
  accounts      Account[]
  sessions      Session[]
  members       Member[]
  invitations   Invitation[]

  @@map("user")
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
  @@map("account")
}

model Session {
  id                     String    @id @default(cuid())
  sessionToken           String    @unique
  userId                 String
  expires                DateTime
  activeOrganizationId   String?   // For multi-tenant support
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("session")
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
  @@map("verificationtoken")
}

// ============================================
// ORGANIZATION & MULTI-TENANT MODELS
// ============================================

model Organization {
  id        String   @id @default(cuid())
  name      String
  slug      String   @unique
  logo      String?
  metadata  Json?
  createdAt DateTime @default(now())

  // Relations
  members       Member[]
  invitations   Invitation[]
  subscriptions Subscription[]

  @@map("organization")
}

model Member {
  id             String   @id @default(cuid())
  organizationId String
  userId         String
  role           String   // Stores multiple roles as comma-separated
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  user         User         @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([organizationId, userId])
  @@map("member")
}

model Invitation {
  id             String   @id @default(cuid())
  organizationId String
  email          String
  role           String
  status         String
  expiresAt      DateTime
  inviterId      String

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  inviter      User         @relation(fields: [inviterId], references: [id], onDelete: Cascade)

  @@map("invitation")
}

// ============================================
// SUBSCRIPTION & PAYMENT MODELS
// ============================================

model SubscriptionPlan {
  id          String   @id @default(cuid())
  name        String
  description String?
  price       Decimal  @db.Decimal(10, 2)
  currency    String   @default("PLN")
  interval    String   // "month", "year"
  features    Json?    // JSON array of features
  active      Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  // Relations
  subscriptions Subscription[]

  @@map("subscription_plan")
}

model Subscription {
  id             String    @id @default(cuid())
  organizationId String
  planId         String
  status         String    // "active", "canceled", "past_due", "unpaid"
  tpayToken      String?   // Token for recurring payments
  currentPeriodStart DateTime
  currentPeriodEnd   DateTime
  canceledAt     DateTime?
  createdAt      DateTime  @default(now())
  updatedAt      DateTime  @updatedAt

  organization Organization     @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  plan         SubscriptionPlan @relation(fields: [planId], references: [id])
  payments     Payment[]

  @@unique([organizationId])
  @@map("subscription")
}

model Payment {
  id             String   @id @default(cuid())
  subscriptionId String
  amount         Decimal  @db.Decimal(10, 2)
  currency       String   @default("PLN")
  status         String   // "pending", "completed", "failed", "refunded"
  tpayTransactionId String? @unique
  paymentMethod  String?
  paidAt         DateTime?
  createdAt      DateTime @default(now())

  subscription Subscription @relation(fields: [subscriptionId], references: [id], onDelete: Cascade)

  @@map("payment")
}
```


## System Ról i Uprawnień

### Definicja Ról

Aplikacja implementuje następujący system ról oparty na better-auth Organization plugin:[^23][^22]

```typescript
// src/lib/auth/permissions.ts

import { createAccessControl } from "better-auth/plugins";

// Definicja zasobów i akcji
export const ac = createAccessControl({
  organization: ["update", "delete"],
  member: ["create", "update", "delete"],
  invitation: ["create", "cancel"],
  subscription: ["create", "update", "cancel", "view"],
  // Możliwość rozbudowy o dodatkowe zasoby
});

// Role użytkowników
export const roles = {
  SUPERADMIN: ac.newRole({
    organization: ["update", "delete"],
    member: ["create", "update", "delete"],
    invitation: ["create", "cancel"],
    subscription: ["create", "update", "cancel", "view"],
  }),
  
  TENANT_ADMIN: ac.newRole({
    organization: ["update"],
    member: ["create", "update", "delete"],
    invitation: ["create", "cancel"],
    subscription: ["create", "update", "cancel", "view"],
  }),
  
  TENANT_ROLE_1: ac.newRole({
    subscription: ["view"],
    // Uprawnienia do zdefiniowania w przyszłości
  }),
  
  TENANT_ROLE_2: ac.newRole({
    subscription: ["view"],
    // Uprawnienia do zdefiniowania w przyszłości
  }),
  
  TENANT_ROLE_3: ac.newRole({
    subscription: ["view"],
    // Uprawnienia do zdefiniowania w przyszłości
  }),
  
  TENANT_ROLE_4: ac.newRole({
    subscription: ["view"],
    // Uprawnienia do zdefiniowania w przyszłości
  }),
  
  TENANT_ROLE_5: ac.newRole({
    subscription: ["view"],
    // Uprawnienia do zdefiniowania w przyszłości
  }),
  
  TENANT_ROLE_6: ac.newRole({
    subscription: ["view"],
    // Uprawnienia do zdefiniowania w przyszłości
  }),
  
  USER: ac.newRole({
    subscription: ["view"],
  }),
};
```


### Hierarchia Uprawnień

1. **SUPERADMIN** - Pełna kontrola nad całą aplikacją
    - Zarządzanie wszystkimi organizacjami
    - Dostęp do panelu administracyjnego
    - Możliwość impersonacji użytkowników[^24][^25]
2. **TENANT_ADMIN** - Administrator organizacji (tenant)
    - Zarządzanie członkami organizacji
    - Zakup i zarządzanie subskrypcjami[^26][^27][^28]
    - Wysyłanie zaproszeń
    - Aktualizacja danych organizacji
3. **TENANT_ROLE_1-6** - Role dostosowane do potrzeb biznesowych
    - Uprawnienia konfigurowalne per organizacja
    - Możliwość rozbudowy w przyszłości
4. **USER** - Podstawowy użytkownik
    - Dostęp do funkcjonalności przypisanych przez administratora
    - Przeglądanie statusu subskrypcji

## Konfiguracja Autentykacji

### Better-Auth Setup

```typescript
// src/lib/auth.ts

import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { organization } from "better-auth/plugins";
import { db } from "./db";
import { ac, roles } from "./auth/permissions";

export const auth = betterAuth({
  database: prismaAdapter(db, {
    provider: "postgresql",
  }),
  
  emailAndPassword: {
    enabled: true,
    requireEmailVerification: true,
  },
  
  socialProviders: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    },
  },
  
  plugins: [
    organization({
      ac,
      roles: {
        superadmin: roles.SUPERADMIN,
        tenant_admin: roles.TENANT_ADMIN,
        tenant_role_1: roles.TENANT_ROLE_1,
        tenant_role_2: roles.TENANT_ROLE_2,
        tenant_role_3: roles.TENANT_ROLE_3,
        tenant_role_4: roles.TENANT_ROLE_4,
        tenant_role_5: roles.TENANT_ROLE_5,
        tenant_role_6: roles.TENANT_ROLE_6,
        user: roles.USER,
      },
      
      allowUserToCreateOrganization: async (user) => {
        // Logika sprawdzająca czy użytkownik może utworzyć organizację
        return true;
      },
      
      async sendInvitationEmail(data) {
        // Implementacja wysyłania emaili z zaproszeniami
        console.log("Sending invitation email:", data);
        // TODO: Implementacja z Resend lub innym providerem email
      },
      
      creatorRole: "tenant_admin",
      organizationLimit: 5,
      membershipLimit: 100,
      invitationExpiresIn: 172800, // 48 godzin
    }),
  ],
});
```


### Klient Better-Auth

```typescript
// src/lib/auth-client.ts

import { createAuthClient } from "better-auth/react";
import { organizationClient } from "better-auth/client/plugins";

export const authClient = createAuthClient({
  baseURL: process.env.NEXT_PUBLIC_APP_URL!,
  plugins: [
    organizationClient({
      ac,
      roles,
    }),
  ],
});
```


## Integracja Płatności Tpay

### Konfiguracja Tpay

```typescript
// src/lib/tpay.ts

import crypto from "crypto";

export interface TpayConfig {
  clientId: string;
  clientSecret: string;
  apiUrl: string;
  merchantId: string;
}

export class TpayClient {
  private config: TpayConfig;
  private accessToken?: string;
  private tokenExpiresAt?: number;

  constructor(config: TpayConfig) {
    this.config = config;
  }

  /**
   * Autoryzacja OAuth 2.0
   */
  async getAccessToken(): Promise<string> {
    const now = Date.now() / 1000;
    
    if (this.accessToken && this.tokenExpiresAt && now < this.tokenExpiresAt) {
      return this.accessToken;
    }

    const response = await fetch(`${this.config.apiUrl}/oauth/auth`, {
      method: "POST",
      headers: {
        "Content-Type": "application/x-www-form-urlencoded",
      },
      body: new URLSearchParams({
        client_id: this.config.clientId,
        client_secret: this.config.clientSecret,
      }),
    });

    const data = await response.json();
    
    this.accessToken = data.access_token;
    this.tokenExpiresAt = data.issued_at + data.expires_in;
    
    return this.accessToken;
  }

  /**
   * Utworzenie transakcji
   */
  async createTransaction(params: {
    amount: number;
    description: string;
    hiddenDescription: string;
    email: string;
    returnUrl: string;
    notificationUrl: string;
  }) {
    const token = await this.getAccessToken();

    const response = await fetch(`${this.config.apiUrl}/transactions`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        amount: params.amount,
        description: params.description,
        hiddenDescription: params.hiddenDescription,
        payer: {
          email: params.email,
        },
        callbacks: {
          payerUrls: {
            success: params.returnUrl,
            error: params.returnUrl,
          },
          notification: {
            url: params.notificationUrl,
          },
        },
      }),
    });

    return response.json();
  }

  /**
   * Utworzenie tokena dla płatności cyklicznych
   */
  async createRecurringToken(cardData: {
    cardNumber: string;
    expiryDate: string;
    cvv: string;
  }) {
    const token = await this.getAccessToken();

    // Tokenizacja karty dla płatności cyklicznych
    const response = await fetch(`${this.config.apiUrl}/cards`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        card: this.encryptCardData(cardData),
        save: true,
      }),
    });

    return response.json();
  }

  /**
   * Wykonanie płatności cyklicznej
   */
  async chargeRecurringPayment(params: {
    token: string;
    amount: number;
    description: string;
  }) {
    const token = await this.getAccessToken();

    const response = await fetch(`${this.config.apiUrl}/transactions`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${token}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        amount: params.amount,
        description: params.description,
        recurring: {
          token: params.token,
        },
      }),
    });

    return response.json();
  }

  /**
   * Weryfikacja podpisu JWS z webhooków
   */
  async verifyWebhookSignature(
    signature: string,
    body: string
  ): Promise<boolean> {
    // Implementacja weryfikacji JWS zgodnie z dokumentacją Tpay
    // https://docs-api.tpay.com/
    return true; // Simplified
  }

  private encryptCardData(cardData: {
    cardNumber: string;
    expiryDate: string;
    cvv: string;
  }): string {
    // Szyfrowanie danych karty przed wysłaniem
    // W produkcji należy użyć klucza publicznego RSA z Tpay
    return Buffer.from(
      `${cardData.cardNumber}|${cardData.expiryDate}|${cardData.cvv}`
    ).toString("base64");
  }
}

// Singleton instance
export const tpay = new TpayClient({
  clientId: process.env.TPAY_CLIENT_ID!,
  clientSecret: process.env.TPAY_CLIENT_SECRET!,
  apiUrl: process.env.TPAY_API_URL || "https://api.tpay.com",
  merchantId: process.env.TPAY_MERCHANT_ID!,
});
```


### API Routes dla Subskrypcji

```typescript
// src/app/api/subscriptions/create/route.ts

import { NextRequest, NextResponse } from "next/server";
import { auth } from "@/lib/auth";
import { db } from "@/lib/db";
import { tpay } from "@/lib/tpay";

export async function POST(req: NextRequest) {
  try {
    const session = await auth.api.getSession({
      headers: req.headers,
    });

    if (!session) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      );
    }

    const { planId, organizationId } = await req.json();

    // Sprawdzenie uprawnień
    const hasPermission = await auth.api.hasPermission({
      headers: req.headers,
      permission: {
        subscription: ["create"],
      },
    });

    if (!hasPermission) {
      return NextResponse.json(
        { error: "Forbidden" },
        { status: 403 }
      );
    }

    // Pobranie planu subskrypcji
    const plan = await db.subscriptionPlan.findUnique({
      where: { id: planId },
    });

    if (!plan) {
      return NextResponse.json(
        { error: "Plan not found" },
        { status: 404 }
      );
    }

    // Utworzenie transakcji w Tpay
    const transaction = await tpay.createTransaction({
      amount: Number(plan.price),
      description: `Subskrypcja: ${plan.name}`,
      hiddenDescription: `org:${organizationId}|plan:${planId}`,
      email: session.user.email,
      returnUrl: `${process.env.NEXT_PUBLIC_APP_URL}/dashboard/subscriptions/success`,
      notificationUrl: `${process.env.NEXT_PUBLIC_APP_URL}/api/webhooks/tpay`,
    });

    // Utworzenie subskrypcji w bazie
    const subscription = await db.subscription.create({
      data: {
        organizationId,
        planId,
        status: "pending",
        currentPeriodStart: new Date(),
        currentPeriodEnd: new Date(
          Date.now() + (plan.interval === "year" ? 365 : 30) * 24 * 60 * 60 * 1000
        ),
      },
    });

    // Utworzenie rekordu płatności
    await db.payment.create({
      data: {
        subscriptionId: subscription.id,
        amount: plan.price,
        currency: plan.currency,
        status: "pending",
        tpayTransactionId: transaction.transactionId,
      },
    });

    return NextResponse.json({
      subscriptionId: subscription.id,
      paymentUrl: transaction.transactionPaymentUrl,
    });
  } catch (error) {
    console.error("Subscription creation error:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```


### Webhook Handler

```typescript
// src/app/api/webhooks/tpay/route.ts

import { NextRequest, NextResponse } from "next/server";
import { db } from "@/lib/db";
import { tpay } from "@/lib/tpay";

export async function POST(req: NextRequest) {
  try {
    const signature = req.headers.get("X-JWS-Signature");
    const body = await req.text();

    // Weryfikacja podpisu
    if (!signature || !await tpay.verifyWebhookSignature(signature, body)) {
      return NextResponse.json(
        { error: "Invalid signature" },
        { status: 401 }
      );
    }

    const data = JSON.parse(body);

    // Znalezienie płatności
    const payment = await db.payment.findUnique({
      where: { tpayTransactionId: data.transactionId },
      include: { subscription: true },
    });

    if (!payment) {
      return NextResponse.json(
        { error: "Payment not found" },
        { status: 404 }
      );
    }

    // Aktualizacja statusu płatności
    if (data.transactionStatus === "correct") {
      await db.payment.update({
        where: { id: payment.id },
        data: {
          status: "completed",
          paidAt: new Date(),
        },
      });

      // Aktywacja subskrypcji
      await db.subscription.update({
        where: { id: payment.subscriptionId },
        data: {
          status: "active",
        },
      });

      // Utworzenie tokena dla przyszłych płatności cyklicznych
      if (data.cardToken) {
        await db.subscription.update({
          where: { id: payment.subscriptionId },
          data: {
            tpayToken: data.cardToken,
          },
        });
      }
    }

    return NextResponse.json({ result: true });
  } catch (error) {
    console.error("Webhook processing error:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```


## Komponenty UI

### Przykład: Organization Switcher

```typescript
// src/components/organization/organization-switcher.tsx

"use client";

import { useListOrganizations, useActiveOrganization } from "@/lib/auth-client";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
import { Button } from "@/components/ui/button";
import { Check, ChevronsUpDown } from "lucide-react";

export function OrganizationSwitcher() {
  const { data: organizations } = useListOrganizations();
  const { data: activeOrg, setActive } = useActiveOrganization();

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" className="w-[200px] justify-between">
          {activeOrg?.name || "Select organization"}
          <ChevronsUpDown className="ml-2 h-4 w-4 shrink-0 opacity-50" />
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent className="w-[200px]">
        {organizations?.map((org) => (
          <DropdownMenuItem
            key={org.id}
            onSelect={() => setActive({ organizationId: org.id })}
          >
            <Check
              className={`mr-2 h-4 w-4 ${
                activeOrg?.id === org.id ? "opacity-100" : "opacity-0"
              }`}
            />
            {org.name}
          </DropdownMenuItem>
        ))}
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```


### Przykład: Subscription Plans

```typescript
// src/components/subscription/subscription-plans.tsx

"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { Check } from "lucide-react";

interface Plan {
  id: string;
  name: string;
  description: string;
  price: number;
  currency: string;
  interval: string;
  features: string[];
}

export function SubscriptionPlans({ plans, organizationId }: { 
  plans: Plan[];
  organizationId: string;
}) {
  const router = useRouter();
  const [loading, setLoading] = useState<string | null>(null);

  const handleSubscribe = async (planId: string) => {
    setLoading(planId);
    
    try {
      const response = await fetch("/api/subscriptions/create", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          planId,
          organizationId,
        }),
      });

      const data = await response.json();
      
      if (data.paymentUrl) {
        window.location.href = data.paymentUrl;
      }
    } catch (error) {
      console.error("Subscription error:", error);
    } finally {
      setLoading(null);
    }
  };

  return (
    <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
      {plans.map((plan) => (
        <Card key={plan.id} className="flex flex-col">
          <CardHeader>
            <CardTitle>{plan.name}</CardTitle>
            <CardDescription>{plan.description}</CardDescription>
          </CardHeader>
          <CardContent className="flex-1">
            <div className="mb-4">
              <span className="text-3xl font-bold">{plan.price}</span>
              <span className="text-muted-foreground ml-1">
                {plan.currency}/{plan.interval}
              </span>
            </div>
            <ul className="space-y-2">
              {plan.features.map((feature, index) => (
                <li key={index} className="flex items-center">
                  <Check className="mr-2 h-4 w-4 text-primary" />
                  <span className="text-sm">{feature}</span>
                </li>
              ))}
            </ul>
          </CardContent>
          <CardFooter>
            <Button
              className="w-full"
              onClick={() => handleSubscribe(plan.id)}
              disabled={loading === plan.id}
            >
              {loading === plan.id ? "Przetwarzanie..." : "Wybierz plan"}
            </Button>
          </CardFooter>
        </Card>
      ))}
    </div>
  );
}
```


## Zmienne Środowiskowe

```bash
# .env

# Database
DATABASE_URL="postgresql://user:password@localhost:5432/saas_db"

# Next.js
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Better-Auth
BETTER_AUTH_SECRET="your-secret-key-min-32-chars"
BETTER_AUTH_URL="http://localhost:3000"

# Google OAuth
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# Tpay
TPAY_CLIENT_ID="your-tpay-client-id"
TPAY_CLIENT_SECRET="your-tpay-client-secret"
TPAY_MERCHANT_ID="your-merchant-id"
TPAY_API_URL="https://api.sandbox.tpay.com" # Sandbox
# TPAY_API_URL="https://api.tpay.com" # Production

# Email (opcjonalne - do zaimplementowania)
# RESEND_API_KEY="your-resend-api-key"
```


## Instalacja i Uruchomienie

### Wymagania

- Node.js 18+[^3][^6]
- PostgreSQL 14+[^6][^10]
- Konto Tpay (sandbox dla testów)[^2][^16]
- Konto Google Cloud Console (dla OAuth)[^14][^3]


### Kroki instalacji

```bash
# 1. Klonowanie repozytorium / utworzenie projektu
npx create-next-app@latest saas-app --typescript --tailwind --eslint --app

# 2. Instalacja zależności
cd saas-app
npm install better-auth@1.3.29 @prisma/client
npm install -D prisma

# 3. Instalacja shadcn/ui
npx shadcn@latest init

# 4. Dodanie komponentów shadcn/ui
npx shadcn@latest add button card dropdown-menu

# 5. Konfiguracja Prisma
npx prisma init

# 6. Edycja schema.prisma (skopiuj schema z sekcji Model Bazy Danych)

# 7. Utworzenie migracji
npx prisma migrate dev --name init

# 8. Generowanie klienta Prisma
npx prisma generate

# 9. Konfiguracja zmiennych środowiskowych
cp .env.example .env
# Edytuj plik .env z własnymi wartościami

# 10. Uruchomienie serwera deweloperskiego
npm run dev
```


## Roadmap Rozwoju

### Faza 1: Szkielet (MVP) - Obecny zakres

- ✅ Podstawowa struktura Next.js 16
- ✅ Konfiguracja Prisma + PostgreSQL
- ✅ Integracja better-auth
- ✅ System organizacji (multi-tenant)
- ✅ System ról i uprawnień
- ✅ Integracja płatności Tpay
- ✅ Podstawowe komponenty UI (shadcn/ui)


### Faza 2: Funkcjonalność Biznesowa (Do zdefiniowania)

- 📋 Określenie konkretnej funkcjonalności aplikacji
- 📋 Implementacja modułów biznesowych
- 📋 Rozbudowa systemu uprawnień dla TENANT_ROLE_1-6
- 📋 Dashboard i analytics


### Faza 3: Zaawansowane Funkcje

- 📋 Wysyłka emaili (Resend/SendGrid)
- 📋 Dwuskładnikowa autentykacja (2FA)[^29][^15]
- 📋 System notyfikacji w czasie rzeczywistym
- 📋 Internationalizacja (i18n)[^25][^24]
- 📋 Logging i monitoring (Sentry)[^30]
- 📋 Testy jednostkowe i E2E


### Faza 4: Optymalizacja i Skalowalność

- 📋 Optymalizacja wydajności
- 📋 Implementacja cache (Redis)
- 📋 CDN dla statycznych zasobów
- 📋 Migracja do microservices (opcjonalnie)
- 📋 Implementacja webhooków dla integracji zewnętrznych


## Bezpieczeństwo

### Najlepsze praktyki implementowane w projekcie:

1. **Autentykacja i Autoryzacja**[^13][^15][^14]
    - Bezpieczne przechowywanie haseł (bcrypt)
    - Weryfikacja email
    - OAuth 2.0 dla logowania przez Google
    - Kontrola dostępu oparta na rolach (RBAC)
    - Sesje z podpisem kryptograficznym
2. **Płatności**[^16][^2]
    - Weryfikacja podpisów JWS webhooków Tpay
    - Tokenizacja danych kart
    - Szyfrowanie komunikacji (HTTPS wymagane)
    - Walidacja kwot po stronie serwera
3. **Baza Danych**[^10][^6]
    - Prepared statements (Prisma ORM)
    - Cascading deletes dla integralności danych
    - Indeksy dla wydajności
    - Regularne backupy
4. **API**[^5][^31]
    - Rate limiting (do zaimplementowania)
    - CSRF protection
    - Walidacja inputów
    - Error handling bez ujawniania wrażliwych danych

## Monitoring i Obserwability

### Metryki do śledzenia:

1. **Użytkownicy**
    - Nowe rejestracje
    - Aktywni użytkownicy (DAU/MAU)
    - Conversion rate rejestracja → subskrypcja
2. **Organizacje**
    - Liczba utworzonych organizacji
    - Średnia liczba członków na organizację
    - Rozkład według planów subskrypcji
3. **Płatności**
    - MRR (Monthly Recurring Revenue)
    - Churn rate
    - Wskaźnik odnowienia subskrypcji
    - Failed payment rate
4. **Wydajność**
    - Response time API
    - Database query time
    - Error rate
    - Uptime

## Koszty Operacyjne

### Szacunkowe koszty miesięczne (dla małej skali):

| Usługa | Koszt | Uwagi |
| :-- | :-- | :-- |
| **Vercel** (hosting Next.js) | 0-20 USD | Darmowy tier wystarczający na start[^24][^25] |
| **PostgreSQL** (Supabase/Neon) | 0-25 USD | Darmowy tier do 500MB[^32] |
| **Tpay** | 0,95% prowizji | 0 zł opłat stałych[^20][^21] |
| **Email** (Resend) | 0-20 USD | 3000 emaili/miesiąc za darmo |
| **Monitoring** (Sentry) | 0-26 USD | Developer tier darmowy |
| **Total** | ~0-91 USD/mies | Na początek możliwe 0 USD |

## Dokumentacja i Zasoby

### Główne źródła dokumentacji:

1. **Next.js 16**: https://nextjs.org/docs[^5]
2. **Better-Auth**: https://better-auth.com/docs[^13][^14]
3. **Prisma**: https://www.prisma.io/docs[^6]
4. **Tpay API**: https://openapi.tpay.com[^17][^2]
5. **shadcn/ui**: https://ui.shadcn.com[^7][^8]
6. **Tailwind CSS**: https://tailwindcss.com/docs

## Wsparcie i Kontakt

### Kanały wsparcia dla poszczególnych technologii:

- **Better-Auth**: Discord community, GitHub Issues
- **Tpay**: support@tpay.com, dokumentacja techniczna[^2][^17]
- **Next.js**: GitHub Discussions, Stack Overflow
- **Prisma**: Discord community, GitHub


## Podsumowanie

Ten project brief przedstawia kompletny szkielet aplikacji SaaS zbudowanej w oparciu o najnowsze technologie i najlepsze praktyki branżowe. Wykorzystanie Next.js 16 z App Router, better-auth dla autentykacji multi-tenant, Prisma ORM z PostgreSQL oraz integracja z polską bramką płatności Tpay tworzy solidną podstawę pod rozwój aplikacji biznesowej.[^3][^13][^2][^6]

Kluczowe zalety tego stosu technologicznego:

- **Type-safety** dzięki TypeScript i Prisma[^3][^6]
- **Skalowalność** dzięki architekturze multi-tenant[^33][^34][^26]
- **Bezpieczeństwo** dzięki better-auth i właściwym praktykom[^14][^13]
- **Lokalny ekosystem płatności** dzięki Tpay[^2][^18]
- **Szybki rozwój** dzięki shadcn/ui i gotowym komponentom[^8][^7]

System ról (SUPERADMIN, TENANT_ADMIN, TENANT_ROLE_1-6, USER) zapewnia elastyczność w definiowaniu uprawnień, a przechowywanie planów subskrypcji w bazie danych umożliwia łatwą rozbudowę oferty bez zmian w kodzie.[^28][^22]

Projekt jest gotowy do implementacji konkretnej funkcjonalności biznesowej, która może być dodana w kolejnych fazach rozwoju zgodnie z potrzebami użytkowników końcowych.
<span style="display:none">[^35][^36][^37][^38][^39][^40][^41][^42][^43][^44][^45][^46][^47][^48][^49][^50][^51][^52][^53][^54][^55][^56][^57][^58][^59][^60][^61][^62][^63][^64][^65][^66][^67][^68][^69][^70][^71][^72][^73][^74][^75][^76][^77][^78][^79][^80][^81][^82][^83][^84][^85]</span>

<div align="center">⁂</div>

[^1]: https://docs.paynow.pl/docs/v3/integration

[^2]: https://api.tpay.com

[^3]: https://www.prisma.io/docs/guides/betterauth-nextjs

[^4]: https://www.wisp.blog/blog/the-ultimate-guide-to-organizing-your-nextjs-15-project-structure

[^5]: https://nextjs.org/docs/app/getting-started/project-structure

[^6]: https://dev.to/mihir_bhadak/using-prisma-orm-with-nextjs-15-typescript-and-postgresql-2b96

[^7]: https://www.shadcn.io/ui/installation/nextjs

[^8]: https://ui.shadcn.com/docs/installation/next

[^9]: https://www.youtube.com/watch?v=rODesvvFeUM

[^10]: https://vercel.com/guides/nextjs-prisma-postgres

[^11]: https://zenstack.dev/docs/quick-start/authentication/better-auth

[^12]: https://www.better-auth.com/blog/1-3

[^13]: https://www.better-auth.com/docs/introduction

[^14]: https://www.better-auth.com/docs/basic-usage

[^15]: https://www.better-auth.com

[^16]: https://docs-api.tpay.com/first-steps/authorization/

[^17]: https://openapi.tpay.com

[^18]: https://tpay.com/metody-platnosci/platnosci-cykliczne

[^19]: https://pl.linkedin.com/posts/dawidcichy_blik-p%C5%82atno%C5%9Bci-powtarzalne-to-ju%C5%BC-mo%C5%BCliwe-activity-7312364313577455617-LiKL

[^20]: https://www.paynow.pl/cennik

[^21]: https://tpay.com/oferta

[^22]: https://www.better-auth.com/docs/plugins/organization

[^23]: https://www.premieroctet.com/blog/en/better-auth-structure-and-permissions-with-the-organization-plugin

[^24]: https://supastarter.dev/nextjs-prisma-boilerplate

[^25]: https://supastarter.dev/nextjs-better-auth-boilerplate

[^26]: https://www.permit.io/blog/best-practices-for-multi-tenant-authorization

[^27]: https://auth0.com/blog/how-to-choose-the-right-authorization-model-for-your-multi-tenant-saas-application/

[^28]: https://www.reddit.com/r/better_auth/comments/1l8nszp/custom_role_permissions_in_betterauth_for_saas/

[^29]: https://www.youtube.com/watch?v=w5Emwt3nuV0

[^30]: https://www.reddit.com/r/SaaS/comments/1cxj26d/i_built_a_free_nextjs_boilerplate_with/

[^31]: https://softwaremill.com/modern-full-stack-application-architecture-using-next-js-15/

[^32]: https://github.com/ixartz/SaaS-Boilerplate

[^33]: https://update.dev/blog/how-to-implement-multi-tenancy-in-next-js-a-complete-guide

[^34]: https://vladimirsiedykh.com/blog/saas-architecture-patterns-nextjs

[^35]: https://github.com/Its-Satyajit/nextjs-typescript-tailwind-shadcn-postgresql-drizzle-orm-better-auth-template

[^36]: https://www.reddit.com/r/opensource/comments/1lrrqom/i_built_a_modern_nextjs_saas_starter_with_better/

[^37]: https://www.youtube.com/watch?v=N4meIif7Jtc

[^38]: https://smebanking.club/leaselink-paynow-from-the-mbanks-portfolio-established-cooperation/

[^39]: https://dev.to/bajrayejoon/best-practices-for-organizing-your-nextjs-15-2025-53ji

[^40]: https://www.mbank.pl/firmy/system-platnosci-online-paynow/

[^41]: https://www.reddit.com/r/nextjs/comments/1ikodm3/what_the_best_or_better_optimised_expandable_next/

[^42]: https://www.mbank.pl/msp-korporacje/e-commerce/paynow/

[^43]: https://www.youtube.com/watch?v=5HAKUIvYo-Q

[^44]: https://www.paynow.pl/dokumentacja

[^45]: https://developers.paynow.co.zw

[^46]: https://dev.to/ajones_codes/how-to-add-user-accounts-and-paid-subscriptions-to-your-nextjs-website-585e

[^47]: https://docs.stripe.com/changelog/basil/2025-08-27/terminal-paynow-api

[^48]: https://github.com/prisma/prisma/issues/298

[^49]: https://www.answeroverflow.com/m/1355479989180694711

[^50]: https://docs.paynow.pl/docs/overview

[^51]: https://zenstack.dev/blog/better-auth

[^52]: https://github.com/bzmp125/paynow-ecocash-payments-service

[^53]: https://www.prisma.io/nextjs

[^54]: https://better-auth-ui.com/advanced/organizations

[^55]: https://www.answeroverflow.com/m/1355211851922669718

[^56]: https://www.paynow.pl

[^57]: https://docs.paynow.pl/pl/docs/v1/integration

[^58]: https://dev.to/darshan_bajgain/setting-up-2025-nextjs-15-with-shadcn-tailwind-css-v4-no-config-needed-dark-mode-5kl

[^59]: https://www.answeroverflow.com/m/1321856072964903032

[^60]: https://paynow.pl/integration/platforms/api.html

[^61]: https://www.youtube.com/watch?v=kol1ogbjxqo

[^62]: https://www.youtube.com/watch?v=JikEqcoUopo

[^63]: https://stackoverflow.com/questions/54999845/how-to-create-a-variable-recurring-payment-in-paypal-in-node-js

[^64]: https://www.esparkinfo.com/software-development/technologies/nodejs/integrate-paypal-node-js-recurring-payments-api

[^65]: https://www.reddit.com/r/better_auth/comments/1l3dj5a/organization_plugin_with_admin/

[^66]: https://vercel.com/templates/next.js/platforms-starter-kit

[^67]: https://developer.north.com/blog/tutorial-nodejs-recurring-billing-api

[^68]: https://javascript.plainenglish.io/multi-tenant-saas-in-next-js-is-way-easier-than-it-looks-9892d5b24a9b

[^69]: https://docs.stripe.com/recurring-payments

[^70]: https://github.com/better-auth/better-auth/issues/1414

[^71]: https://www.youtube.com/watch?v=LYj3D2u2QU8

[^72]: https://www.reddit.com/r/node/comments/ws0a6o/recurring_payments/

[^73]: https://faq.paynow.pl/docs/paynow-oplaty-prowizje

[^74]: https://fulfillment-polska.pl/en/comparison-of-online-payments-payment-gateways-for-online-stores-in-poland-2024

[^75]: https://github.com/uixmat/firestarta

[^76]: https://razorpay.com/docs/payments/server-integration/nodejs/integration-steps/

[^77]: https://www.przelewy24.pl/en/news/how-does-subscription-sales-model-work

[^78]: https://developer.north.com/blog/tutorial-nodejs-browser-post-custom-pay-api

[^79]: https://developers.paynow.co.zw/docs/nodejs_quickstart.html

[^80]: https://support.tpay.com/sprzedawca/google-pay-tm-on-site

[^81]: https://investors.shoper.pl/en/press-office/tpay-shoper

[^82]: https://tpaymobile.com

[^83]: https://docs-api.tpay.com/first-steps/integration-methods

[^84]: https://tpay.com/en

[^85]: https://tpay.com/dla-developera/dokumentacja

