project     := aic8800d80
version     := 1.0
curpwd      := $(shell pwd)
# kver        ?= $(shell uname -r)
# fedoraver   := $(shell sed -n 's/.*Fedora release \([^ ]*\).*/\1/p' /etc/fedora-release 2>/dev/null || echo 0)
rpmtype     ?= s

# Call from the repo root with:
# make -f .copr/Makefile srpm outdir=".out" spec=".copr/aic8800d80.spec"
# make -f .copr/Makefile srpm outdir=".out" spec="fedora/nct6687d.spec"
# rm -rf .out && mkdir .out && make -f .copr/Makefile clean srpm outdir=.out rpmtype=b
srpm: install-git
	$(eval commitcount := $$(shell git rev-list --all --count 2>/dev/null))
	$(eval commithash  := $$(shell git rev-parse --short HEAD 2>/dev/null))

	$(eval pkgnamever  := ${project}-${version}.${commitcount})
	$(eval pkgsrcdir   := .tmp/${pkgnamever}/${project})
	$(eval kmodnamever := ${project}-kmod-${version}.${commitcount})
	$(eval kmodsrcdir  := .tmp/${kmodnamever}/${project}-kmod)

	mkdir -p ${kmodsrcdir}
	cp -r drivers/aic8800/* ${kmodsrcdir}
	cd .tmp && tar -czvf ${kmodnamever}.tar.gz ${kmodnamever} && cd -

	mkdir -p ${pkgsrcdir}
	cp aic.rules ${pkgsrcdir}
	cp -r fw ${pkgsrcdir}
	cp -r modprobe ${pkgsrcdir}
	cp -r usb_modeswitch ${pkgsrcdir}
	cd .tmp && tar -czvf ${pkgnamever}.tar.gz ${pkgnamever} && cd -	

	mkdir -p .tmp/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
	cp .tmp/*.tar.gz .tmp/rpmbuild/SOURCES/
	
	cp .copr/*.spec .tmp/rpmbuild/SPECS/
	sed -i "s/MAKEFILE_PKGVER/${version}.${commitcount}/g" .tmp/rpmbuild/SPECS/*
	sed -i "s/MAKEFILE_COMMITHASH/${commithash}/g" .tmp/rpmbuild/SPECS/*

	rpmbuild -b${rpmtype} --define "_topdir ${curpwd}/.tmp/rpmbuild" .tmp/rpmbuild/SPECS/*.spec

	cp -r .tmp/rpmbuild/{RPMS,SRPMS}/* $(outdir) 2> /dev/null | true

install-git:
	@if ! command -v git > /dev/null; then \
		dnf install -y git; \
	fi

clean:
	rm -rf .tmp
