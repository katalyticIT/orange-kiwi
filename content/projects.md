---
title: 'Our partners'
date: 2026-12-13
type: landing

sections:

  - block: steps
    id: projects
    content:
      title: Our Expertise
      text: Projects Successfully Implemented for Clients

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
      spacing:
        # Reihenfolge: [Oben, Rechts, Unten, Links]
        padding: ["0rem", "0", "0rem", "0"]
      layout: horizontal
      marker_style: icon
      connector: none


  - block: cta-image-paragraph
    id: examples
    content:
      items:

        - title: Kubernetes Mutation – Surgical Precision at Blazing Speed
          text: Say goodbye to complex DSLs and slow admission controllers. We're excited to unveil the latest architectural leap for kTailor, the ultra-lightweight mutation engine for K8s!
                *Why kTailor is a game-changer for your cluster:*
          feature_icon: check
          features:
            - "Zero Learning Curve: No Rego, no complex logic. If you can write a standard ConfigMap, you’re already a kTailor expert."
            - "High-Performance Caching: Thanks to our Go-native Informer, templates are cached in real-time. Mutation latency? Practically zero."
            - "Enterprise Governance: - Choose between central templates for admin-approved, hardened configuration or local templates for developer-driven flexibility within their own namespace."
          image: kTailor_made_suit_640x381.webp

        - title: Time travel for containers
          text: Software development in the financial sector also involves extensive testing — especially with regard to how the software handles time-related issues.
                But the *cloud* has no clock you can tweak to test the software's behavior.<br/><br/>
                Using the open-source software “libfaketime”, containers can be “shifted through time” *without requiring any changes to the application, the code, or the image*. It is even possible to run tests with hundreds of containers in parallel and at different points in time.<br/><br/>
                At the data center of Finanz Informatik, the central IT services provider for all German savings banks, we successfully integrated a time-stamping process into the CI/CD environment using libfaketime. Read here to learn what a solution in a Kubernetes environment looks like.
          image: Delorean_Libfaketime_Container.webp

        - title: A LLM for chemical reasoning. On premise.
          text: In summer 2025 ether0 was released, a large language model (LLM) for reasoning in chemical science. Too big to run it locally? Not if you know how to do it.<br/><br/>
                We encapsulated it into a docker image and placed it successfully on a local appliance, running Linux with two standard GPU. The model worked fine on our appliance and answered our questions fluently.<br/><br/>
                Considering a trial placement? Then please contact us.
          image: protein-illustration.jpeg

        - title: A digital lab assistant with speech recognition that follows your every command. Without the cloud.
          text: As part of a proof of concept, we had the opportunity to work directly in a chemical laboratory. The task was to enhance a glovebox with a voice-based digital assistant.<br/><br/>
                All software components ran containerized on a device in the laboratory, using mainly open source components.
                The user interacted with his digital assistant via a Bluetooth headset, leaving his hands free for work,
                while the assistant took control of the glove box and carried out the commands given to it.<br/><br/>
                All this was achieved with 100% local components. No GDPR issues, no lengthy approval processes with the IT department, no hassle with the union. <br/><br/>
                Just getting the job done.
          image: glovebox.webp


    design:
      # Section background color (CSS class)
      css_class: "bg-gray-100 dark:bg-gray-900"




---
