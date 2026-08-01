# tnnr.loll
Cpm1
extends "base.html" %}

{% block content %}
<div class="max-w-3xl mx-auto relative">
    <div class="absolute -top-8 left-1/2 -translate-x-1/2 h-44 w-44 rounded-full bg-[var(--cyan)] opacity-15 blur-3xl pointer-events-none"></div>

    <!-- Hero -->
    <div class="text-center mb-6 relative">

        <h1 class="text-5xl sm:text-6xl lg:text-7xl font-display tracking-tight leading-none">
            CPM Account <span class="cpm-gradient">Editor</span>
        </h1>
        <style>
            .trust-heading {
                color: #19E8FF;
                font-weight: 700;
                letter-spacing: -0.02em;
                text-shadow: 0 -1px 0 rgba(255, 255, 255, 0.18), 0 0 28px rgba(25, 232, 255, 0.26), 0 0 54px rgba(25, 232, 255, 0.20);
                animation: trust-fade-in 0.72s ease-out both;
            }

            .premade-account-cta {
                animation: trust-fade-in 0.72s ease-out 0.08s both;
            }

            .premade-account-cta:hover {
                box-shadow: 0 22px 52px rgba(0, 245, 255, 0.24), 0 16px 42px rgba(124, 60, 255, 0.24), 0 0 34px rgba(20, 241, 217, 0.14);
            }

            .premade-account-cta:active {
                transform: translateY(0) scale(0.98);
            }

            @keyframes trust-fade-in {
                from {
                    opacity: 0;
                    transform: translateY(10px);
                }
                to {
                    opacity: 1;
                    transform: translateY(0);
                }
            }
        </style>
        <div class="mt-8 flex flex-col items-center gap-6">
            <h2 class="trust-heading font-display text-3xl sm:text-4xl lg:text-5xl leading-none">Don't trust me?</h2>
            <a href="https://www.tnnr.lol"
               class="premade-account-cta btn-primary inline-flex items-center justify-center gap-x-3 px-6 sm:px-8 py-4 rounded-2xl text-xs sm:text-sm font-extrabold tracking-[0.16em] uppercase text-center">
                <i class="fa-solid fa-user-shield"></i>
                <span>Get a Premade CPM Account →</span>
            </a>
        </div>
    </div>

    <!-- Login Card -->
    <div class="glass premium-card rounded-[2rem] p-6 sm:p-8 overflow-hidden">
        <div class="absolute top-0 right-0 h-32 w-32 rounded-full bg-[var(--purple)] opacity-20 blur-3xl"></div>
        <div class="mb-7">
            <div class="section-header mb-2">Secure session</div>
            <div class="font-display text-2xl sm:text-3xl tracking-tight">Sign in with your CPM account</div>
            <div class="text-sm text-[var(--muted)] mt-2 leading-6">We'll load your current progress and let you modify it through the website controls.</div>
        </div>

        <form method="POST" action="{{ url_for('login') }}" class="space-y-5">
            <div>
                <label class="block text-sm font-semibold text-[var(--muted)] mb-2">CPM Email Address</label>
                <input type="email" name="email" required
                       class="cpm-input px-5 py-4 text-sm"
                       placeholder="you@gmail.com">
            </div>

            <div>
                <label class="block text-sm font-semibold text-[var(--muted)] mb-2">CPM Password</label>
                <input type="password" name="password" required
                       class="cpm-input px-5 py-4 text-sm"
                       placeholder="••••••••">
            </div>

            <button type="submit"
                    class="btn-primary w-full mt-2 flex items-center justify-center gap-x-3 font-extrabold py-4 rounded-2xl text-sm tracking-[0.18em] uppercase">
                <i class="fa-solid fa-right-to-bracket"></i>
                <span>LOGIN &amp; LOAD ACCOUNT</span>
            </button>
        </form>

        <div class="mt-6 flex items-center justify-center gap-2 text-[11px] text-[var(--muted)]">
            <i class="fa-solid fa-shield-halved text-[var(--teal)]"></i>
            <span>After login, confirm your game session status in the in-page prompt before opening the dashboard.</span>
        </div>
    </div>
</div>
{% endblock %}