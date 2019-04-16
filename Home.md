vpNews.setPageTransformer(false, NewsCardsPagerTransformerShift(0F))  

inner class NewsCardsPagerTransformerShift(
        private val startOffset: Float
    ) : ViewPager.PageTransformer {
        override fun transformPage(page: View, position: Float) {
            val absPosition = Math.abs(position - startOffset)
            val scaleFactor = Math.max(0.7f, 1 - Math.abs(position - 0.14285715f))
            if (absPosition >= 1) {
                page.scaleY = scaleFactor
            } else {
                page.scaleY = (scaleFactor - 1) * absPosition + 1
            }
        }

    }