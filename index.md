---
layout: home
---


<p class="announce">{{ site.announce }}</p>

This FHE School is a **five-day course** on **Fully Homomorphic Encryption** (FHE) taking place in the **Republic of Korea** in **spring 2027**. It has been more than ten years since the last school dedicated to FHE. Since then, the field has matured from theoretical constructions to deployable systems. The school will give a new generation of researchers and engineers a consolidated view of the state of the art, from theory to practice. The school targets cryptography **PhD students**, young **researchers** and cryptographic **engineers** with a background in algebra, general cryptography and basic programming.


## Registration & Details
Registrations will open soon, but in the meantime, if you are interested in attending and would like to **guess the location of the school**, please fill in [this form](https://docs.google.com/forms/d/e/1FAIpQLSfW73lWAuWybL_ZYLQNy0CXA--O9xbUs9oUQ-Uc56RX5opl4g/viewform?usp=dialog) if you have a Google account, or send us an email following [this template](#email-template) otherwise.

- {: .where} Republic of Korea <span class="flap" role="img" aria-label="secret location"></span>
- {: .when-item} Monday 17 – Friday 21 May 2027 <small><em>(to be confirmed)</em></small>

## Program
The program balances **practice-oriented content** with the **theoretical notions** required to understand and assess FHE schemes. It includes classes on the main **FHE schemes** and how they can interact with other **Privacy Enhancing Technologies** (PET), **security of lattice-based schemes** and how to use real-world tools to assess it, FHE **implementation** and acceleration on GPUs and other hardware, and on FHE applications such as **machine learning** and blockchain.

## Sponsors
We are looking for **sponsors**! Your support directly helps keep registration **accessible for students** and academics, brings the global FHE community together in person, and supports the training of the engineers and researchers who will build and deploy FHE in the coming years. **If you are interested in supporting the school, please get in touch with us.**

## Contact
- {: .contact-line} <span>**fheschool2027@desilo.ai** - Ilaria Chillotti, Wonseok Choi, Young-Sik Kim, Damien Ligier, Xianhui Lu and Ruida Wang</span> 

{% capture email_template %}{% include_relative email_form_template.md %}{% endcapture %}
<dialog id="email-template" class="tpl-dialog" aria-label="Email template">
  <pre class="tpl-code"><code>{{ email_template | remove: '```' | strip | escape }}</code></pre>
  <div class="tpl-actions">
    <button type="button" class="tpl-copy">Copy</button>
    <button type="button" class="tpl-close">Close</button>
  </div>
</dialog>
