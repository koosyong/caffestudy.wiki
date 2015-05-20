### [test_*.cpp 목록](https://github.com/BVLC/caffe/tree/master/src/caffe/test)

카테고리를 나눠봅시다. 

# 작동 예제군

* 주실행 예제
    * test_caffe_main 
    * test_benchmark (optional)  

* 기본 자료구조 예제
    * test_syncedmem  
    * test_blob  

* 불명
    * test_platform  
    * test_common (what is it?)
    * test_util_blas  

* 내부작동 예제
    * test_internal_thread  

* 데이터 입출력 예제
    * test_data_transformer 
    * test_db  
    * test_io  

* 모델 및 파라미터 입출력 예제
    * test_protobuf
    * test_upgrade_proto (obosolite)  

* 망 형성 예제
    * test_net    
    * test_layer_factory  

* 유틸리티성 예제
    * test_math_functions  
    * test_random_number_generator  
    * test_filler  

# 레이어 예제군

* 레이어 예제 (중요)
    * test_data_layer 
    * test_image_data_layer 
    * test_memory_data_layer
    * test_convolution_layer
    * test_im2col_kernel  
    * test_im2col_layer   
    * test_inner_product_layer
    * test_solver  
    * test_pooling_layer  
    * test_accuracy_layer  
    * test_argmax_layer
    * test_eltwise_layer  

* 레이어 예제 (hdf5 데이터 핸들링)
    * test_hdf5data_layer  
    * test_hdf5_output_layer  

* 레이어 예제 (일반)
    * test_concat_layer  
    * test_softmax_layer  
    * test_softmax_with_loss_layer  
    * test_tanh_layer  
    * test_threshold_layer  

* 레이어 예제 (기타)
    * test_contrastive_loss_layer   
    * test_deconvolution_layer  
    * test_dummy_data_layer  
    * test_euclidean_loss_layer  
    * test_flatten_layer  
    * test_gradient_based_solver  
    * test_hinge_loss_layer  
    * test_infogain_loss_layer    
    * test_lrn_layer  
    * test_maxpool_dropout_layers  
    * test_multinomial_logistic_loss_layer  
    * test_mvn_layer  
    * test_neuron_layer    
    * test_power_layer  
    * test_sigmoid_cross_entropy_loss_layer  
    * test_slice_layer  
    * test_split_layer  
    * test_stochastic_pooling  

> 대략 나누어봤는데 부분부분은 제 자신, 모호하기도 합니다. 확실하신 내용은 수정, 변경해주세요.