---
layout: default
title: CV / Resume
navbar_title: CV/Resume
---

<div class="row">
    <div class="col-12">
        <div class="d-flex justify-content-between align-items-center mb-3">
            <h2 class="m-0">CV / Resume</h2>
            <a class="btn btn-primary" href="{{ '/assets/Pooyan_CV.pdf' | relative_url }}" download>
                <i class="fas fa-download"></i> Download PDF
            </a>
        </div>

        <div class="bg-white shadow-sm rounded-xl p-2" style="height: 85vh; overflow-y: auto;">
            <embed
                src="{{ '/assets/Pooyan_CV.pdf' | relative_url }}"
                type="application/pdf"
                width="100%"
                height="100%"
                style="min-height: 82vh; border: none;">
        </div>

        <p class="text-muted mt-2">
            If the CV does not display above, you can
            <a href="{{ '/assets/Pooyan_CV.pdf' | relative_url }}" target="_blank">open it in a new tab</a>
            or use the download button.
        </p>
    </div>
</div>
