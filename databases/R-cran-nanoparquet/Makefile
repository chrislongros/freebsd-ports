PORTNAME=	nanoparquet
DISTVERSION=	0.5.0
CATEGORIES=	databases
DISTNAME=	${PORTNAME}_${DISTVERSION}

MAINTAINER=	chris.longros@gmail.com
COMMENT=	Read and write Parquet files without external dependencies
WWW=		https://cran.r-project.org/package=nanoparquet

LICENSE=	MIT

TEST_DEPENDS=	R-cran-bit64>0:devel/R-cran-bit64 \
		R-cran-DBI>0:databases/R-cran-DBI \
		R-cran-hms>0:devel/R-cran-hms \
		R-cran-mockery>0:devel/R-cran-mockery \
		R-cran-pillar>0:devel/R-cran-pillar \
		R-cran-processx>0:sysutils/R-cran-processx \
		R-cran-rprojroot>0:devel/R-cran-rprojroot \
		R-cran-spelling>0:textproc/R-cran-spelling \
		R-cran-testthat>0:devel/R-cran-testthat \
		R-cran-tzdb>0:devel/R-cran-tzdb \
		R-cran-withr>0:devel/R-cran-withr

USES=		cran:auto-plist,compiles

.include <bsd.port.mk>
