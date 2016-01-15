

`/home/smcmich1/repo/visionworkbench/build/include/vw/Image/PixelMask.h: In instantiation of ‘vw::PixelMask<ChildT>::operator vw::PixelMask<ChildT>::channel_type() const [with ChildT = vw::math::Vector<int, 2ul>; vw::PixelMask<ChildT>::channel_type = int]’:
<SNIP>
stereo_corr.cc:169:9:   required from here
/home/smcmich1/repo/visionworkbench/build/include/vw/Image/PixelMask.h:128:8: error: invalid application of ‘sizeof’ to incomplete type ‘boost::STATIC_ASSERTION_FAILURE<false>’
        BOOST_STATIC_ASSERT(CompoundNumChannels<ChildT>::value == 1);
`  
This is means that you are trying to store results using a plain pixel pixel type when you should be using a masked pixel type.