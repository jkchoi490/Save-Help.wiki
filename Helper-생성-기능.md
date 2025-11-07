- Helper Controller
```
 @Operation(summary = "Helper 생성", description = "새로운 Helper를 등록합니다.")
    @PostMapping
    public ResponseEntity<HelperResponseDto> create(@RequestBody HelperRequestDto dto) {
        return ResponseEntity.ok(helperService.createHelper(dto));
    }
```
- Helper Service
```

@Service
@RequiredArgsConstructor
@Transactional
public class HelperService {

private final HelperRepository helperRepository;
}
```

- HelperResponseDto
```
@Builder
@AllArgsConstructor
@Getter
public class HelperResponseDto {
    private Long id;
    private String name;
    private HelperRole role;
    private Long centerId;
    private Long hospitalId;
    private String phoneNumber;
    private boolean available;

    public HelperResponseDto(Helper helper) {
        this.id = helper.getId();
        this.name = helper.getName();
        this.role = helper.getRole();
        this.centerId = helper.getCommunityCenter() != null ? helper.getCommunityCenter().getId() : null;
        this.hospitalId = helper.getHospital() != null ? helper.getHospital().getId() : null;
        this.phoneNumber = helper.getPhoneNumber();
        this.available = helper.isAvailable();
    }
}


```
- HelperRepository

```
public interface HelperRepository extends JpaRepository<Helper, Long> {

}


```

- createHelper 메서드

```
public HelperResponseDto createHelper(HelperRequestDto dto) {
        CommunityCenter center = dto.getCenterId() != null
                ? centerRepository.findById(dto.getCenterId())
                .orElseThrow(() -> new EntityNotFoundException("Center not found"))
                : null;

        Hospital hospital = dto.getHospitalId() != null
                ? hospitalRepository.findById(dto.getHospitalId())
                .orElseThrow(() -> new EntityNotFoundException("Hospital not found"))
                : null;

        Helper helper = new Helper();
        helper.setName(dto.getName());
        helper.setRole(dto.getRole());
        helper.setCommunityCenter(center);
        helper.setHospital(hospital);
        helper.setPhoneNumber(dto.getPhoneNumber());
        helper.setAvailable(dto.isAvailable());

        Helper saved = helperRepository.save(helper);
        return toDto(saved);
    }


```

- PostMapping <br>
@PostMapping이란? 


- Swagger 문서화
```
@Operation(summary = "Helper 생성", description = "새로운 Helper를 등록합니다.")
```