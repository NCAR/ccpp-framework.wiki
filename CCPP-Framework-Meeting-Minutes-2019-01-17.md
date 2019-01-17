# Proposal to provide a portable interface for 'blocked' host model data
## Current `ccpp_capgen` host model interface
```
   subroutine CAM_ccpp_physics_initialize(suite_name)
   
      character(len=*),   intent(in)    :: suite_name

      call ccpp_physics_initialize(suite_name, pcols, pver, pverp, begchunk,   &
           endchunk, pcnst, ix_qv, ix_qc, ix_qr, CPDAIR, RGAS, LATVAP, PSTD,   &
           RHOFW, lblk, state, tend, timestep, errmsg, errflg)
   
   end subroutine CAM_ccpp_physics_initialize
```
## Proposed `ccpp_capgen` host model interface
```
   use <module>, only: <thread_block_begin>
   use <module>, only: <thread_block_end>
   private
   type :: ccpp_field_ptr_2d_kind_phys_t
      real(kind_phys), pointer :: field(:,:)
   end type ccpp_field_ptr_2d_kind_phys_t

   type(ccpp_field_ptr_2d_kind_phys_t), allocatable :: ccpp_state_u(:)
   type(ccpp_field_ptr_2d_kind_phys_t), allocatable :: ccpp_state_v(:)
   type(ccpp_field_ptr_2d_kind_phys_t), allocatable :: ccpp_state_t(:)

contains

   subroutine CAM_ccpp_physics_initialize(suite_name)
   
      character(len=*),   intent(in)    :: suite_name

      integer :: ccpp_alloc_loop1

      allocate(ccpp_state_u(<thread_block_begin>:<thread_block_end>))
      allocate(ccpp_state_v(<thread_block_begin>:<thread_block_end>))
      allocate(ccpp_state_t(<thread_block_begin>:<thread_block_end>))
      do ccpp_alloc_loop1 = <thread_block_begin>, <thread_block_end>
         ccpp_state_u(ccpp_alloc_loop1) = state(ccpp_alloc_loop1)%u
         ccpp_state_v(ccpp_alloc_loop1) = state(ccpp_alloc_loop1)%v
         ccpp_state_t(ccpp_alloc_loop1) = state(ccpp_alloc_loop1)%t
      end do

      call ccpp_physics_initialize(suite_name, pcols, pver, pverp, begchunk,   &
           endchunk, pcnst, ix_qv, ix_qc, ix_qr, CPDAIR, RGAS, LATVAP, PSTD,   &
           RHOFW, lblk, ccpp_state_u, ccpp_state_v, ccpp_state_t, tend, timestep, errmsg, errflg)
   
   end subroutine CAM_ccpp_physics_initialize
```
