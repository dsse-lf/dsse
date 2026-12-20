# Build the DSSE ISO working draft with Metanorma.
#
# Prefer a local `metanorma` on PATH. If METANORMA_DOCKER=1, use the official
# metanorma/metanorma image instead.

SRC := document.adoc
DOCKER_IMAGE ?= metanorma/metanorma:latest
# Optional, e.g. DOCKER_PLATFORM=linux/amd64. Leave empty to use the native
# multi-arch tag (amd64 and arm64 are published for metanorma/metanorma).
DOCKER_PLATFORM ?=

# Stable metanorma/metanorma image: Fontist works with license acceptance.
# Override (e.g. METANORMA_FLAGS='--no-install-fonts --continue-without-fonts')
# if Fontist misbehaves in a given environment.
METANORMA_FLAGS ?= --agree-to-terms

ifeq ($(METANORMA_DOCKER),1)
DOCKER_PLATFORM_FLAG := $(if $(DOCKER_PLATFORM),--platform $(DOCKER_PLATFORM),)
METANORMA := docker run --rm $(DOCKER_PLATFORM_FLAG) -v "$(CURDIR)":/metanorma -w /metanorma $(DOCKER_IMAGE) metanorma
else
METANORMA := metanorma
endif

.PHONY: all html xml doc clean

all: html

html:
	$(METANORMA) $(METANORMA_FLAGS) -t iso -x html,html_alt $(SRC)

xml:
	$(METANORMA) $(METANORMA_FLAGS) -t iso -x xml $(SRC)

doc:
	$(METANORMA) $(METANORMA_FLAGS) -t iso -x doc $(SRC)

site:
	$(METANORMA) site generate

clean:
	rm -rf document.xml document.html document-alt.html document.doc \
		document.err document.err.html relaton iev document*.rxl _site
