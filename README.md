# challengeliteratura
packagecom.example.demo;

importjakarta.persistence.Entity
importjakarta.persistence.table

@Entity
@TAble(name = "libros")
public class libro {

    @Id@GeneratesValue(strategy = GenerationTyoe.IDENTITY)
    private Long id

    private String titulo;

    private String idioma;

    private int numeroDescargas

    @ManyToOne
    @JoinColumn(name = autor.id)
    private Autor autor;

    public Long getId() {
        retun id;    
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitulo() {
        return titulo
    }

    public void setTitulo(String titulo) {
        this.titulo = titulo;
    }

    public String getIdioma() {
        return idioma
    }

    public void setIdioma( String idioma) {
        this.idioma = idioma;
    }

    public int getNumeroDescargas() {
        return numeroDescargas;
    }
    public void setNumeroDescargas(int numeroDescargas) {
        this.numeroDescargas = numeroDescargas;
    }

    public void setAutor(Autor autor) {
        this.autor = autor;
    }

    @Override
    public String toString () {
        return "libro{"
        "id=" +
        ", titulos=" + titulo + ´/´´
        ", idioma=" + idioma + ´/´´
        ", numeroDescargas=" + ´/´´
        ", autor=" + ´/´´
        ´}´
    }




}
