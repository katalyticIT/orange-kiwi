---
title: 'Our partners'
date: 2026-12-13
type: landing

sections:

  - block: steps
    id: network
    content:
      title: The network
      text: More important than ever
#      items:
#        - title: Welcome to the Container World
#          text: Modern applications run in containers. Is your application ready for boxing?
#          icon: code-bracket
#        - title: Continuous Integration & Delivery
#          text: CI/CD allows teams to release code changes more frequently and reliably, keeping your application up to date and secure. 
#          icon: link
#        - title: Kubernetes - the platform
#          text: Kubernetes is the platform for running containers in a scalable and secure manner—on-premises or as a hosted service.
#          icon: rocket-launch
    design:
      background:
        # Pfad relativ zu assets/media/
        image:
          filename: graphene-net-darkgrey_1563x880_blue1.jpg	# graphene-net-grey_1563x880.webp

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
      spacing:
        # Reihenfolge: [Oben, Rechts, Unten, Links]
        padding: ["0rem", "0", "0rem", "0"]
      layout: horizontal
      marker_style: icon
      connector: none


  - block: cta-image-paragraph
    id: solutions
    content:
      items:


        - title: ITP - your partner for innovation and digital transformation in IT
          text: <a href="https://itp-world.com/">ITP</a> is an independent German IT service provider that we work with. They deliver secure, reliable and cost-effective IT solutions to its clients which are companies in the financial sector, as well as large enterprises in industry, retail, services and public administration.<br/><br/>
                With over 20 years of experience and industry expertise, they are the ideal partner for modern IT solutions of any scale and complexity.
          feature_icon: bolt
#          features:
#            - "foo"
#            - "bar"
          image: itp+logo.webp

        - title: Paramus AI
          text: AI doesn't have to be a big deal, nor does it have to be expensive or to run somewhere in the cloud. <a href="https://www.paramus.ai">Paramus.ai</a> offers software for chemistry that can run on a local Windows computer.<br/><br/>
                It currently offers various AI models with over 1,000 chemical skills. Try it out and contact our partner at paramus.ai .
          feature_icon: check
          image: paramus.webp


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





---
