package mk.ukim.finki.wp.lab.model;

import jakarta.persistence.*;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.NoArgsConstructor;
import lombok.ToString;

import java.util.ArrayList;
import java.util.List;

@Data
@NoArgsConstructor
@Entity
public class Venue {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String description;

    @OneToMany(mappedBy = "venue")
    @ToString.Exclude
    @EqualsAndHashCode.Exclude
    private List<Workshop> workshops = new ArrayList<>();

    public Venue(String name, String description) {
        this.name = name;
        this.description = description;
    }
}Даниела Стојчевска 243161
