---
title: 'Home'
date: 2026-12-13
type: landing

sections:

#  - block: hero
#    content:
#      eyebrow: Beacon for product teams
#      title: Accelerating Digital Transformation
#      text: Capture feedback from every channel — Slack, email, support, in-app — and let AI surface what matters.
#      primary_action:
#        text: Start free
#        url: "#pricing"
#        icon: rocket-launch
#        style: gradient
#      secondary_action:
#        text: How it works
#        url: "#how-it-works"
#        icon: play-circle
#        style: ghost
#      announcement:
#        badge:
#          text: NEW
#          color: primary
#        text: AI roadmap pull is live.
#        link:
#          text: Read more
#          url: "#features"
#      trust:
#        stars: 5
#        text: "**4.9/5** from 1,200+ product teams"
#      # To switch to a split layout with a product mockup, uncomment the media block
#      # below and set `design.layout: split-left` (or `split-right` / `stacked`):
#      # media:
#      #   type: image
#      #   src: dashboard.png
#      #   dark_src: dashboard-dark.png   # optional dark-mode variant
#      #   alt: Beacon dashboard
#    design:
#      spacing:
#        padding: [0, 0, 0, 0]
#        margin: [0, 0, 0, 0]
#      css_class: "dark"
#      section_break:
#        # Fade the hero's bottom edge into the dark logos band beneath (matches its bg-gray-900)
#        fade_bottom: "#101828"
#      background:
#        # Deep navy base; radial glow paints a soft violet spotlight from above
#        color: "#0a0e27"
#        gradient:
#          type: radial
#          start: "rgba(124,58,237,0.45)"
#          end: "transparent"
#          position: "50% -10%"
#          shape: ellipse
#          size: "80% 80%"
#        # Mesh orbs add depth and atmosphere on top of the radial glow
#        gradient_mesh:
#          enable: true
#          style: orbs
#          intensity: medium
#          animation: pulse
#          colors: ["primary-500/25", "secondary-500/25"]
#          orb_count: 2
#          positions: ["top-1/3 left-1/4", "bottom-1/3 right-1/4"]
#          sizes: ["w-[32rem] h-[32rem]", "w-[26rem] h-[26rem]"]

#  - block: logos
#    content:
#      title: Trusted by product teams at
#      items:
#        - icon: brands/github
#          name: GitHub
#        - icon: brands/google
#          name: Google
#        - icon: brands/microsoft
#          name: Microsoft
#        - icon: brands/nvidia
#          name: NVIDIA
#        - icon: brands/openai
#          name: OpenAI
#        - icon: brands/anthropic
#          name: Anthropic
#        - icon: brands/stripe
#          name: Stripe
#        - icon: brands/vercel
#          name: Vercel
#    design:
#      layout: marquee
#      # White logos read cleanly against the dark band; both styles work — see logos block schema
#      logo_style: white
#      logo_size: md
#      marquee_speed: 35
#      # `dark` activates child components' `dark:` variants, `bg-gray-900` paints the band.
#      # Extends the dark zone from the hero, so the hero's fade-bottom no longer reveals a light strip.
#      css_class: "dark bg-gray-900"
#      spacing:
#        padding: ["2rem", 0, "2rem", 0]

#  - block: stats
#    content:
#      items:
#        - statistic: "12k+"
#          description: |
#            Signals captured  
#            per day
#        - statistic: "85%"
#          description: |
#            Less time spent  
#            triaging feedback
#        - statistic: "3.2×"
#          description: |
#            Faster roadmap  
#            decisions
#    design:
#      layout: minimal
#      numbers_gradient: true
#      css_class: "bg-white dark:bg-gray-900"
#      spacing:
#        padding: ["3rem", 0, "3rem", 0]

  - block: steps
    id: how-it-works
    content:
      title: Accelerating Digital Transformation
      text: Welcome to the new paradigm of application operations
      items:
        - title: Welcome to the Container World
          text: Modern applications run in containers. Is your application ready for boxing?
          icon: code-bracket
        - title: Continuous Integration & Delivery
          text: CI/CD allows teams to release code changes more frequently and reliably, keeping your application up to date and secure. 
          icon: link
        - title: Kubernetes - the platform
          text: Kubernetes is the platform for running containers in a scalable and secure manner—on-premises or as a hosted service.
          icon: rocket-launch
    design:
      background:
        # Pfad relativ zu assets/media/
        image:
          filename: graphene-net-darkgrey_1563x880_blue1.jpg
          # Abdunklung des Bildes (0.0 = hell, 1.0 = komplett schwarz)
          filters:
            brightness: 0.4
          # Positionierung: center, top, bottom, left, right
          position: center
          # Skalierung: cover (füllend), contain, actual
          size: cover
          # Parallax-Effekt beim Scrollen (true/false)
          parallax: false
        # Erzwingt helle Schrift auf dunklem Bild (true/false)
        text_color_light: true

      layout: horizontal
      marker_style: icon
      connector: none


  - block: cta-image-paragraph
    id: solutions
    content:
      items:

        - title: Transforming IT
          text: Just as a catalyst accelerates a reaction without compromising the integrity of the product, katalytic IT accelerates your digital transformation. We guide you on your journey towards Kubernetes and Docker. Our main focus is on the chemical industry and the financial sector – both areas in which many services need to be run on-premises.
          feature_icon: check
#          features:
#            - "One-line install (JS snippet or SDK)"
#            - "30+ integrations out of the box"
#            - "AI synthesis from day one"
          # Pexels — Rodrigo Santos / photo 3888151 (free for commercial use)
          image: makers-shipping.jpg
#          button:
#            text: Start free
#            url: "#pricing"

        - title: Why katalytic IT?
          text: With katalytic IT, creativity meets opportunity. Whatever you're building, we're here to help you take the first step with confidence. Driven by curiosity and built on purpose, this is where bold thinking meets thoughtful execution. Let’s shape the future together.
          feature_icon: bolt
          features:
            - "Molecular Precision: We treat infrastructure like a laboratory experiment: reproducible, documented, and immutable."
            - "Operational Stability: Self-healing systems ensure that your critical plant data and control systems remain online 24/7."
            - "Scalable Innovation: We empower your R&D teams to scale computational power instantly, turning days of simulation into hours."
          # Pexels — Anna Shvets / photo 5716018 (free for commercial use)
          image: chem-IT.827x576.jpg
#          button:
#            text: Book a demo
#            url: "https://beacon.example.com/demo"

    design:
      # Section background color (CSS class)
      css_class: "bg-gray-100 dark:bg-gray-900"

  - block: cta-image-paragraph
    id: aboutus
    content:
      items:
        - title: About us
          text: At katalytic IT, we have over 30 years of experience in information technology. Reliability, traceability and modularity are key elements of our company philosophy.<br/><br/>
                Starting with VAX and AIX systems, we have come all the way through Windows and Linux to Docker and Kubernetes. Whether it's Fortran scripts for calculating crystal structures or a Python notebook for data analysis, we've been there.<br/><br/>
                katalytic IT is based in southern Denmark. We look forward to answering your questions in English or German.<br/><br/>
                Let’s build the future of your IT together.
          feature_icon: check
          image: field-1.webp




#  - block: testimonials
#    content:
#      title: ""
#      text: ""
#      items:
#        - name: "Maya Chen"
#          role: "Head of Product at Loop"
#          # Upload image to `assets/media/` and reference the filename here
#          image: "testimonial-1.jpg"
#          text: "We used to triage feedback in five different tools. Beacon clusters everything for us — and our roadmap finally reflects what users actually ask for."
#    design:
#      spacing:
#        # Reduce bottom spacing so the testimonial appears vertically centered between sections
#        padding: ["6rem", 0, 0, 0]


#  - block: faq
#    id: faq
#    content:
#      title: Frequently asked questions
#      subtitle: Everything you need to know before getting started.
#      items:
#        - question: Where is my data hosted?
#          answer: |
#            We default to AWS `us-east-1`, with EU and APAC residency available on Business plans. Beacon is SOC 2 Type II certified and GDPR-compliant — and we never train models on your customer data.
#        - question: Which tools does Beacon integrate with?
#          answer: |
#            30+ integrations across Slack, Linear, Notion, Zendesk, Intercom, Jira, HubSpot, and more. Don't see yours? The Webhooks API takes 5 minutes to wire up.
#        - question: How does the AI clustering work?
#          answer: |
#            Beacon embeds every signal, clusters by semantic similarity, and surfaces themes ranked by frequency, recency, and revenue weight. You see clusters — not raw transcripts — within minutes of installing.
#        - question: Can I migrate from Canny or UserVoice?
#          answer: |
#            Yes. Our import takes a CSV or API key, preserves voter and comment history, and runs in under 10 minutes for most teams. We'll do the migration for you on Business plans.
#        - question: What's the free tier limit?
#          answer: |
#            Up to 5 seats and 500 signals per month, with all core capture and triage features. The free tier doesn't expire.
#        - question: Do you have an SLA?
#          answer: |
#            99.9% uptime SLA on Team and Business plans. Public status page, real-time incident notifications, and post-mortems baked in.

---
